---
name: wang-crypto
description: "Use pure Wang hex-byte cryptographic primitives and conformance test vectors."
---

<!-- wang-library-agent-skill:v1 -->
# wang-crypto

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-crypto`, manifest version `0.2.0`, entry `src/Lib.wang`.
- Source revision: `f9fe28aed3b157b57e6e6f276bd0d49af4ed2f2f` (reviewed source, not a release tag).
- Catalog source evidence: `19bcc762daa36fda8e96c394311f5e5e4b82dc1f` (historical proof may differ from the source revision).
- Declared dependency aliases: none. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/Lib.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `WangCrypto = { git = "https://github.com/neko233-com/wang-crypto", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import WangCrypto;`. Do not silently update an existing lock.

## Choose the API

`AesEncryptBlockHex`, `AesCbcEncryptHex`, `AesCtrHex`, `HkdfSha256Hex`, `EqualHex`

- Check exact key/IV lengths and intended mode; use known public vectors, not real credentials, for local tests.
- Optional independent scram member (scram/.agents/skills/wang-crypto-scram/SKILL.md) uses exact RFC7677 SCRAM-SHA256 Start/BuildFinal/VerifyServerFinal, printable ASCII only, canonical salts, nonce and bounded iterations, no network or implicit RNG. Verified Mac VM/native2/2; root current canonical syntax strict1/38/2. Use exact child v3 lock and explicit CSPRNG Result; legacy RandomHex uses Uuid.New and is not secure.

## Boundaries

- Primitive codec is not audited production cryptosystem; CBC/CTR do not authenticate data. Never use weak random/UUID helpers as key generation proof.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/Crypto.test.wang`.
- Example from repo root: `wang test tests/Crypto.test.wang --strict -j 1` and `wang test tests/Crypto.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.

- Current strict retirement compiler19f2689 CWANG=0 ownership clean and nine exact local vector tests pass. Historical native receipts separate.
