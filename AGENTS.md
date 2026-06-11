> **DOX Core Contract**
> - **Read Before Editing:** Read this file and any child `AGENTS.md` in the subdirectory you are about to touch.
> - **Update After Editing:** If you add a subdir or major component, update the Child DOX Index below.
> - **Hierarchy:** Parent contracts set global rules. Child contracts add local rules. No child may contradict a parent.

# AGENTS.md — WorldMonitor

## Purpose

Real-time global intelligence dashboard. TypeScript SPA (Vite + Preact) with 86 panel components, 60+ Vercel Edge API endpoints, a Tauri desktop app with Node.js sidecar, and a Railway relay service. Aggregates 30+ external data sources across geopolitics, military, finance, climate, cyber, maritime, and aviation domains.

## Repository Map

```
.
├── src/                    # Browser SPA (TypeScript, class-based components)
│   ├── app/                # App orchestration (data-loader, refresh-scheduler, panel-layout)
│   ├── components/         # 86 UI panels + map components (Panel subclasses)
│   ├── config/             # Variant configs, panel/layer definitions, market symbols
│   ├── services/           # Business logic (120+ service files, organized by domain)
│   ├── types/              # TypeScript type definitions
│   ├── utils/              # Shared utilities (circuit-breaker, theme, URL state, DOM)
│   ├── workers/            # Web Workers (analysis, ML/ONNX, vector DB)
│   ├── generated/          # Proto-generated client/server stubs (DO NOT EDIT)
│   ├── locales/            # i18n translation files
│   └── App.ts              # Main application entry
├── api/                    # Vercel Edge Functions (plain JS, self-contained)
│   ├── _*.js               # Shared helpers (CORS, rate-limit, API key, relay)
│   ├── health.js           # Health check endpoint
│   ├── bootstrap.js        # Bulk data hydration endpoint
│   └── <domain>/           # Domain endpoints: aviation, conflict, climate, economic, etc.
├── server/                 # Server-side shared code (bundled into Edge Functions)
│   ├── _shared/            # Redis, rate-limit, LLM, caching, response headers
│   ├── gateway.ts          # Domain gateway factory (CORS, auth, cache tiers)
│   ├── router.ts           # Route matching
│   └── worldmonitor/       # Domain RPC handlers (mirrors proto service structure)
├── proto/                  # Protobuf definitions (sebuf framework)
├── shared/                 # Cross-platform JSON configs (markets, RSS domains)
├── convex/                 # Convex backend (auth, users, payments, alerts, preferences)
├── scripts/                # Seed scripts, build helpers, data fetchers
├── src-tauri/              # Tauri desktop shell (Rust + Node.js sidecar)
├── tests/                  # Unit/integration tests (node:test runner)
├── e2e/                    # Playwright E2E specs
├── docs/                   # Mintlify documentation site
├── docker/                 # Docker build for Railway services
├── deploy/                 # Deployment configs
└── blog-site/              # Static blog (built into public/blog/)
```

## How to Run

```bash
npm install              # Install deps
npm run dev              # Start Vite dev server (full variant)
npm run dev:tech         # Start tech-only variant
npm run typecheck        # tsc --noEmit (strict mode)
npm run typecheck:api    # Typecheck API layer
npm run test:data        # Unit/integration tests
npm run test:sidecar     # Sidecar + API handler tests
npm run test:e2e         # Playwright E2E tests
make generate            # Regenerate proto stubs + OpenAPI specs
```

## Architecture Rules

### Dependency Direction

```
types -> config -> services -> components -> app -> App.ts
```

- `types/` has zero internal imports
- `config/` imports only from `types/`
- `services/` imports from `types/` and `config/`
- `components/` imports from all above
- `app/` orchestrates components and services

### API Layer Hard Constraints

- `api/*.js` files are Vercel Edge Functions — **self-contained JS only**
- They **cannot** import from `../src/` or `../server/` (different runtime)
- Only same-directory `_*.js` helpers and npm packages allowed
- Enforced by `tests/edge-functions.test.mjs` and the pre-push hook esbuild check
- `fetch.bind(globalThis)` is BANNED — use `(...args) => globalThis.fetch(...args)`
- Edge Functions cannot use `node:http`, `node:https`, `node:zlib`
- Always include a `User-Agent` header in server-side fetch calls

### Server Layer

- `server/` code is bundled INTO Edge Functions at deploy time via gateway
- `server/_shared/` contains Redis client, rate limiting, LLM helpers
- All handlers use `cachedFetchJson()` — cache key MUST include request-varying params
- Cache tiers: fast (5m), medium (10m), slow (30m), static (2h), daily (24h)

### Proto Contract Flow

```
proto/ definitions -> buf generate -> src/generated/{client,server}/ -> handlers wire up
```

- GET fields need `(sebuf.http.query)` annotation
- `repeated string` fields need `parseStringArray()` in handler
- `int64` maps to `string` in TypeScript
- Do not hand-edit `src/generated/` — always regenerate via `make generate`

### Adding a New API Endpoint

1. Define proto message in `proto/worldmonitor/<domain>/`
2. Add RPC with `(sebuf.http.config)` annotation
3. Run `make generate`
4. Create handler in `server/worldmonitor/<domain>/`
5. Wire handler in domain's `handler.ts`
6. Use `cachedFetchJson()` with request params in cache key
7. Wire bootstrap hydration in `api/bootstrap.js`
8. Write `seed-meta:<key>` in seed script for health monitoring

### Adding a New Panel

1. Create `src/components/MyPanel.ts` extending `Panel`
2. Register in `src/config/panels.ts`
3. Add to variant configs in `src/config/variants/`
4. Wire data loading in `src/app/data-loader.ts`

## Variant System

The app ships multiple variants controlled by `VITE_VARIANT` env var:

- `full` (default) — all features
- `tech` — technology-focused subset
- `finance` — financial markets focus
- `commodity` — commodity markets focus
- `happy` — positive news only

Config lives in `src/config/variants/`.

## Testing

- **Unit/Integration**: `tests/*.test.{mjs,mts}` using `node:test`
- **Sidecar**: `api/*.test.mjs`, `src-tauri/sidecar/*.test.mjs`
- **E2E**: `e2e/*.spec.ts` using Playwright
- **Visual regression**: golden screenshot comparison per variant

## CI / Pre-Push

Pre-push hook runs: TypeScript check → CJS syntax → esbuild bundle → edge import guardrail → markdown lint → MDX lint → version sync.

CI workflows: `typecheck.yml`, `lint.yml`, `proto-check.yml`, `build-desktop.yml`, `test-linux-app.yml`.

## Deployment

- **Web**: Vercel (auto-deploy on push to main)
- **Relay/Seeds**: Railway (Docker, cron services)
- **Desktop**: Tauri builds via GitHub Actions
- **Docs**: Mintlify (proxied through Vercel at `/docs`)

## Critical Conventions

- Yahoo Finance requests must be staggered with 150ms delays
- New data sources MUST have bootstrap hydration in `api/bootstrap.js`
- Redis seed scripts MUST write `seed-meta:<key>` for health monitoring
- `src/generated/` is DO NOT EDIT — always regenerate

## External References

- `ARCHITECTURE.md` — system reference
- `docs/architecture.mdx` — design philosophy
- `CONTRIBUTING.md` — contributing guide
- `docs/data-sources.mdx` — data sources catalog
- `docs/adding-endpoints.mdx` — endpoint guide
- `docs/api/` — OpenAPI reference

## Child DOX Index

| Path | Purpose |
|---|---|
| `src/AGENTS.md` | Browser SPA source tree |
| `api/AGENTS.md` | Vercel Edge Functions |
| `server/AGENTS.md` | Server-side shared code and domain handlers |
| `convex/AGENTS.md` | Convex backend (auth, payments, alerts) |
| `src-tauri/AGENTS.md` | Tauri desktop shell and Node.js sidecar |
| `proto/AGENTS.md` | Protobuf definitions |
| `tests/AGENTS.md` | Unit and integration tests |
| `e2e/AGENTS.md` | Playwright E2E test specs |
| `scripts/AGENTS.md` | Seed scripts and build helpers |
| `docs/AGENTS.md` | Mintlify documentation site |
| `blog-site/AGENTS.md` | Static blog source |
| `graphify-out/AGENTS.md` | Auto-generated — do not hand-edit |
