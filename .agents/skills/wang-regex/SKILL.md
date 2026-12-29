---
name: wang-regex
description: "Use the documented pure Wang regular-expression subset."
---

<!-- wang-library-agent-skill:v1 -->
# wang-regex

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-regex`, manifest version `0.1.0`, entry `src/lib.wang`.
- Source revision: `d76cdc7fc7fcaf626b7cdc59ade1b08037c6a5ff` (reviewed source, not a release tag).
- Catalog source evidence: `not catalogued (not a runtime proof)` (historical proof may differ from the source revision).
- Declared dependency aliases: none. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/lib.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `regex = { git = "https://github.com/neko233-com/wang-regex", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import regex;`. Do not silently update an existing lock.

## Choose the API

`Validate`, `Find`, `IsMatch`, `FullMatch`, `ReplaceAll`

- Validate syntax before matching, use Find result boundaries, FullMatch for complete input and controlled replacement text.

## Boundaries

- Subset only, no general PCRE/backreference guarantees; bound input and avoid pathological pattern claims.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/Regex.test.wang`.
- Example from repo root: `wang test tests/Regex.test.wang --strict -j 1` and `wang test tests/Regex.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.
