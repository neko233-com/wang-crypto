# wang-crypto

English | [简体中文](README-CN.md)

Pure Wang cryptography primitives on lowercase hex byte strings. No host crypto or bitwise operators; VM, native and AOT run the same code.

- AES-128/192/256 ECB block encrypt/decrypt (`AesEncryptBlockHex` / `AesDecryptBlockHex`), FIPS 197 vectors covered.
- AES-CBC raw and PKCS#7 padded (`AesCbcEncryptRawHex` / `AesCbcDecryptRawHex`, `AesCbcEncryptHex` / `AesCbcDecryptHex`), with padding validation.
- AES-CTR with 128-bit big-endian counter increment (`AesCtrHex`) and little-endian counter (`AesCtrLeHex`, WinZip AES compatible).
- HMAC-SHA1 (`HmacSha1Hex`), PBKDF2-HMAC-SHA1 (`Pbkdf2Sha1Hex`), RFC 2202 / RFC 6070 vectors covered.
- HKDF-SHA256 Extract/Expand one-shot (`HkdfExtractSha256Hex`, `HkdfExpandSha256Hex`, `HkdfSha256Hex`), RFC 5869 vectors covered.
- Constant-time hex compare (`EqualHex`) and random hex bytes from `Uuid.New` (`RandomHex`).

Limits: no AES-GCM/CCM/OCB authenticated modes, no ChaCha20-Poly1305, no asymmetric crypto or key derivation memory-hard modes; AES tables are rebuilt per call, favor throughput only after batching keys. HMAC-SHA1/PBKDF2-HMAC-SHA1 are provided for legacy protocol compatibility (WinZip AES, older ZIP tooling), not as new cryptographic recommendations.

Optional [SCRAM-SHA-256 member](scram/README.md): bounded pure challenge/proof/signature helper (ASCII profile, official vectors), no network or implicit RNG. Root remains independent. **Legacy `RandomHex` uses `Uuid.New` and is not a verified CSPRNG**; for secrets use explicit `Crypto.SecureRandomBytes` Result on supported Wang desktop hosts. `EqualHex` performs a full comparison, but no constant-time compiler certification.

Canonical source: use code-visible `WangCrypto` for the root and `Scram` for optional subdir scram; built-in Crypto remains separate. Keep Git distribution identity and old tags unchanged. Mac strict retirement compiler19f2689062bb CWANG=0 ownership clean, root nine exact synthetic vector tests and SCRAM RFC7677 proof/malformed tests 2/2 actual. No new native or live database claim.
