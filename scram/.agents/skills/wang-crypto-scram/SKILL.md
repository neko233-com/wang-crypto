---
name: wang-crypto-scram
description: Compute strict bounded SCRAM-SHA256 client wire challenge, proof and server signature without transport or credential logging.
---
# Wang SCRAM SHA256

- Use `Scram.ValidCredentials`, `ValidClientNonce`, `Start(user,nonce)`, `BuildFinal(start,serverFirst,password)`, `final.VerifyServerFinal(serverFinal)`. Check both Ok values and verified proof plus explicit protocol completion. Messages are sensitive and single-use, never log or persist, no retries/fallback.
- Caller CSPRNG fresh nonce (recommend 24 raw bytes via checked `Crypto.SecureRandomBytes` Result, hex); printable ASCII credentials only, not full SASLprep. Exact ordered r/s/i, extended nonce, canonical salt8–64B, 4096–100000 iterations. No channel binding or SHA1, no encryption/transport/security certification; fixed-length full signature comparison only.
- Import the same-repo optional `Scram` dependency (subdir `scram`) at exact reviewed source in application's v3 lock. Root crypto and all other packages are separate. Standard compiler Crypto/BaseEnc only, no external C toolchain for this pure protocol.
- `wang check tests/Scram.test.wang --ownership`, VM/native focused `wang test tests --strict -j 1` and native equivalent; official RFC7677 exact vector and malformed challenge 2/2 each verified Mac compiler listed in README; no database.

- Exact canonical source f9fe28aed3b157b57e6e6f276bd0d49af4ed2f2f: strict retirement compiler19f2689 ownership clean and actual RFC7677 proof/malformed 2/2 VM. No live DB/native new claim.
