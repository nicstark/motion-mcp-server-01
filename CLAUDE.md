# CLAUDE.md

Nic's fork of Devon Hillard's MotionMCP (upstream: github.com/devondragon/MotionMCP; `package.json` still points there). An MCP server that wraps Motion's task management API (`https://api.usemotion.com/v1`) for LLMs. Two entry points share all the code: a local stdio server and a remote Cloudflare Worker. The Worker is the deployed one Nic uses as a connector.

## Stack

TypeScript (strict), Node 22.12+ (`mise.toml` pins 24), npm with `package-lock.json`. MCP SDK v1 for stdio; for the Worker, `agents` `createMcpHandler` with a v2 `McpServer` from `@modelcontextprotocol/server` (both pinned exactly). axios, AJV, zod. Tests: vitest, with a second project that runs inside workerd.

## Commands

```bash
npm ci                         # install (the SessionStart hook does this in cloud sessions)
npm run build                  # generate:types (npx tsx) then tsc -> dist/
npm run type-check             # stdio code
npm run worker:type-check      # Worker code (separate tsconfig)
npm test                       # all unit tests: node + worker projects (~10 s, no network)
npm test -- handlers.task      # one file by name fragment
npm run test:worker            # Worker auth tests only (workerd)
npm run test:integration       # LIVE Motion API, needs MOTION_API_KEY
npm run mcp:dev                # stdio server via ts-node
timeout 3s npm run mcp         # startup smoke test after build
npm run worker:dev             # local Worker at http://localhost:8787
npm run worker:deploy          # deploy to Cloudflare (ask Nic first)
```

Before calling work done: `npm run build && npm run worker:type-check && npm test`.

## Env vars

| var | used by | notes |
|---|---|---|
| `MOTION_API_KEY` | stdio server, integration tests, Worker secret | required to talk to Motion |
| `MOTION_MCP_SECRET` | Worker secret | `Authorization: Bearer` token, or in the URL path `/mcp/SECRET` as a fallback |
| `MOTION_MCP_TOOLS` | both | `minimal`, `essential`, `complete` (code default), `custom:a,b`. `wrangler.toml` sets `essential` for the Worker |
| `MOTION_INTEGRATION_PROJECT` | integration tests | project to create test tasks in; default `MCP Integration Tests` |
| `VALIDATION_MODE` | schemas | `strict`, `lenient` (default), `off` |
| `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID` | wrangler | only for `worker:deploy` from a non-interactive session |

Worker secrets are set with `npx wrangler secret put MOTION_API_KEY` / `MOTION_MCP_SECRET`, never in `wrangler.toml`. `.env` is gitignored; copy `.env.example` for local runs.

## Architecture

- `src/mcp-server.ts`: stdio entry (`Server` from MCP SDK v1). `src/worker.ts`: Worker entry, stateless `createMcpHandler` built per request, no Durable Object. Streamable HTTP only (no SSE). Auth by Bearer header or path secret, compared with `timingSafeEqual`.
- `src/handlers/`: one handler per tool, extending `BaseHandler`, `switch(operation)` in `handle()`, routed by `HandlerFactory`.
- `src/tools/`: `ToolDefinitions.ts` (JSON Schemas), `ToolRegistry.ts` (tiers: minimal 3, essential 8, complete 10), `ToolConfigurator.ts`.
- `src/services/motionApi.ts`: the only Motion API client. Caching (`CACHE_TTL`), GET-only retry (`RETRY_CONFIG`), pagination (`LIMITS`). Returns `ListResult<T>` (`{ items, truncation }`).
- `src/utils/`: sanitizing, response formatting, workspace name resolution, AJV validation, `jsonSchemaToZod.ts` (Worker only).

Adding a tool: handler in `src/handlers/`, register in `HandlerFactory`, schema in `ToolDefinitions.ts`, tier in `ToolRegistry.ts`, then `npm run generate:types`.

## Conventions

- Conventional Commits (`feat(tools): ...`, `fix(handlers): ...`). Update `CHANGELOG.md` for user-visible changes.
- Log only to stderr as JSON (`mcpLog`); stdout belongs to the MCP protocol. Never log secrets.
- Errors go back through `formatMcpError`.
- Handler tests mock `MotionApiService` and `WorkspaceResolver`.

## Gotchas

- `src/types/mcp-tool-args.ts` is generated from `ToolDefinitions.ts` by `npm run build`. Don't edit it by hand; commit the regenerated file with schema changes.
- `generate:types` runs `npx tsx`, which is not a devDependency, so the first build downloads it from npm.
- Two tsconfigs: `tsconfig.json` (CommonJS, excludes `worker.ts` and `jsonSchemaToZod.ts`) and `tsconfig.worker.json`. Shared code changes must pass both.
- Worker tests must run in workerd, not Node (`crypto.subtle.timingSafeEqual`, Workers `Request`/`URL`). `vitest.config.mts` injects fake secrets; it is `.mts` because `@cloudflare/vitest-plugin` is ESM-only.
- Integration tests create and delete real tasks and custom fields in Nic's Motion account, run sequentially for rate limits (60 s timeout). Run them only when asked.
- Cloudflare Workers Builds is connected to this repo: a merge to `main` deploys the Worker to production (the live connector Nic uses), and other branches get preview builds. Treat merging as deploying. Nic doesn't run `npm run worker:deploy` from the cloud; ask before deploying.
- `wrangler.toml` keeps both Durable Object migration tags (`v1` creates, `v2` deletes `MotionMCPAgent`). Don't remove them.
- Synced from upstream by copying changes (no shared git history). To sync again, diff upstream from the last synced commit (`82a7728`) and apply; keep the `motion-mcp-server-01` package and Worker names.
- `package.json` `allowScripts` pins the exact `workerd`/`esbuild` versions allowed to run install scripts. Update it when bumping wrangler.
- `AGENTS.md`, `context/` and `context.bak/` are older notes from upstream and partly stale (e.g. "no test suite"). Trust this file and the code. Releasing steps are in `DEVELOPER.md`.
