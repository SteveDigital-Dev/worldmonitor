> **DOX Core Contract**
> - **Read Before Editing:** Read this file and the root `AGENTS.md` before touching anything here.
> - **Hierarchy:** Root contract rules apply. Local rules below are additive.

# tests/AGENTS.md

## Purpose

Unit and integration tests for WorldMonitor's server-side logic, Edge Functions, and API handlers. Uses the `node:test` runner.

## Key Files

- `edge-functions.test.mjs` — validates Edge Function import isolation (no `../src/` or `../server/` imports)
- Other `*.test.{mjs,mts}` — domain-specific unit/integration tests

## Rules

- Run with `npm run test:data`.
- The `edge-functions.test.mjs` test is a hard guardrail — a failure means an Edge Function has an illegal import; fix the import, not the test.
- New tests should use `node:test` and `node:assert` (no Jest, no Vitest here).
- Test files that need Redis must mock `server/_shared/redis.ts` — do not connect to production Redis in tests.
