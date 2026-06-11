> **DOX Core Contract**
> - **Read Before Editing:** Read this file and the root `AGENTS.md` before touching anything here.
> - **Update After Editing:** If you add a new domain handler, note it in the index below.
> - **Hierarchy:** Root contract rules apply. Local rules below are additive.

# server/AGENTS.md

## Purpose

Server-side shared code that is bundled INTO Vercel Edge Functions at deploy time via the gateway. Contains Redis caching, rate limiting, LLM helpers, the domain gateway factory, route matching, and all RPC domain handlers.

## Key Files

- `gateway.ts` — domain gateway factory (CORS, auth, cache tiers)
- `router.ts` — route matching
- `cors.ts` — CORS logic
- `auth-session.ts` — session authentication
- `error-mapper.ts` — error normalization
- `alias-rewrite.ts` — URL alias rewriting

## Key Subdirectories

| Dir | Description |
|---|---|
| `_shared/` | Redis client, rate limiting, LLM helpers, response headers, caching |
| `worldmonitor/` | Domain RPC handlers (mirrors proto service structure) |
| `__tests__/` | Server layer tests |

## Rules

- All handlers MUST use `cachedFetchJson()` from `_shared/` — cache key must include all request-varying params.
- Cache tiers: fast (5m), medium (10m), slow (30m), static (2h), daily (24h) — choose the right tier.
- Redis seed scripts MUST write `seed-meta:<key>` so health monitoring can track them.
- `server/` code is NOT directly callable from the browser — it runs server-side only.
- New domain handlers go in `worldmonitor/<domain>/` and must mirror the proto service structure.
