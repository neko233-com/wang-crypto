---
name: wang-crypto
description: "Use pure Wang hex-byte cryptographic primitives and conformance test vectors."
---

<!-- wang-library-agent-skill:v1 -->
# wang-crypto

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-crypto`, manifest version `0.2.0`, entry `src/lib.wang`.
- Source revision: `fd04495487bf9863039bc96673b518f02a63a513` (reviewed source, not a release tag).
- Catalog source evidence: `v0.1.0` (historical proof may differ from the source revision).
- Declared dependency aliases: none. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/lib.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `crypto = { git = "https://github.com/neko233-com/wang-crypto", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import crypto;`. Do not silently update an existing lock.

## Choose the API

`AesEncryptBlockHex`, `AesCbcEncryptHex`, `AesCtrHex`, `HkdfSha256Hex`, `EqualHex`

- Check exact key/IV lengths and intended mode; use known public vectors, not real credentials, for local tests.

## Boundaries

- Primitive codec is not audited production cryptosystem; CBC/CTR do not authenticate data. Never use weak random/UUID helpers as key generation proof.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/Crypto.test.wang`.
- Example from repo root: `wang test tests/Crypto.test.wang --strict -j 1` and `wang test tests/Crypto.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.
