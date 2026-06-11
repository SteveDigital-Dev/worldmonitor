> **DOX Core Contract**
> - **Read Before Editing:** Read this file and the root `AGENTS.md` before touching anything here.
> - **Update After Editing:** If you add a new proto service, update the root doc references.
> - **Hierarchy:** Root contract rules apply. Local rules below are additive.

# proto/AGENTS.md

## Purpose

Protobuf service definitions using the sebuf framework. These definitions drive API contract generation: running `make generate` produces TypeScript client/server stubs in `src/generated/` and OpenAPI specs.

## Key Files

- `buf.yaml` — Buf CLI configuration
- `worldmonitor/` — service definitions with HTTP annotations per domain

## Rules

- GET request fields need the `(sebuf.http.query)` annotation.
- `repeated string` fields in handlers need `parseStringArray()`.
- `int64` maps to `string` in TypeScript — do not assume numeric types.
- After any proto change, run `make generate` and commit the regenerated `src/generated/` files.
- CI checks proto freshness via `.github/workflows/proto-check.yml` — do not skip this check.
- Do not hand-edit `src/generated/` — it is owned by `make generate`.
