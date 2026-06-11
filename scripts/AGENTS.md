> **DOX Core Contract**
> - **Read Before Editing:** Read this file and the root `AGENTS.md` before touching anything here.
> - **Hierarchy:** Root contract rules apply. Local rules below are additive.

# scripts/AGENTS.md

## Purpose

Seed scripts, build helpers, data fetchers, and audit tools. These are one-off or scheduled maintenance scripts — not part of the deployed runtime.

## Key Scripts

- `ais-relay.cjs` — AIS maritime relay
- `build-sidecar-handlers.mjs` — generates sidecar handler wiring
- `build-agent-skills-index.mjs` — builds agent skills index
- `audit-*.{cjs,mjs}` — audit scripts for API coverage, static contamination, resilience, etc.
- `backfill-*.mjs` — data backfill scripts
- `benchmark-*.mjs` — resilience benchmarks

## Rules

- Redis seed scripts MUST write `seed-meta:<key>` for health monitoring — this is enforced by convention, not tooling.
- New data sources require a seed script that bootstraps their Redis cache via `api/bootstrap.js`.
- Scripts are `.cjs` or `.mjs` — keep consistent with the existing pattern for the domain.
- Do not connect to production Redis with destructive operations without explicit approval.
