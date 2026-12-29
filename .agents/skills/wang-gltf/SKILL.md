---
name: wang-gltf
description: "Load glTF JSON/GLB metadata, accessor and transform data in Wang importers."
---

<!-- wang-library-agent-skill:v1 -->
# wang-gltf

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-gltf`, manifest version `0.1.0`, entry `src/lib.wang`.
- Source revision: `f1dba683d0f3ceae63cc4d70ce0b9e8bd9a3d86a` (reviewed source, not a release tag).
- Catalog source evidence: `v0.3.0` (historical proof may differ from the source revision).
- Declared dependency aliases: none. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/lib.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `gltf = { git = "https://github.com/neko233-com/wang-gltf", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import gltf;`. Do not silently update an existing lock.

## Choose the API

`Parse`, `ParseGlb`, `DecodeAccessor`, `ResolveBuffers`, `WorldMatrices`

- Resolve buffers under an explicitly trusted resource root, inspect accessor error/bounds and handle sparse/layout cases.

## Boundaries

- Resource loader is not a renderer or universal glTF extension implementation; avoid external URI fetch or huge fixture creation.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/Gltf.test.wang`.
- Example from repo root: `wang test tests/Gltf.test.wang --strict -j 1` and `wang test tests/Gltf.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.
