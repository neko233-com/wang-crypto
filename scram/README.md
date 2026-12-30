# wang-crypto-scram

Opt-in pure Wang protocol helper for bounded client SCRAM-SHA-256 (RFC 5802,
[RFC 7677 §3](https://www.rfc-editor.org/rfc/rfc7677.html#section-3)), no
network, credential storage, channel binding, implicit random generation or
external C dependency. Root crypto remains independent. Uses compiler's
standard `Crypto` SHA-256/HMAC/PBKDF2 and `baseenc`.

```wang
import Scram;
const start=Scram.Start(user,freshNonce);
if(start.Ok){
    // Send start.Message exactly once with the chosen protocol's SASL frame.
    const final=Scram.BuildFinal(start,serverFirst,password);
    if(final.Ok){
        // Send final.Message once, only on the same authenticated transport.
        const proved=final.VerifyServerFinal(serverFinal);
        // Require proved AND verified protocol completion before dispatch.
    }
}
```

- Printable ASCII user/password 1–1024 bytes, username escaped for comma and
  equals; no general Unicode SASLprep support. Fresh caller CSPRNG nonce
  16–128 printable ASCII bytes excluding comma/space, recommend 24 random
  bytes hex encoded; stop on `Crypto.SecureRandomBytes` Result failure.
- Exactly required ordered r/s/i challenge attributes, extended matching
  nonce, 8–64-byte canonical padded Base64 salt, 4,096–100,000 iterations,
  whole client bare/server-first ≤2KiB. Reject duplicate/unknown/extensions,
  truncation, malformed base64, downgrade or excessive work. Only the
  non-channel-binding SCRAM SHA256 profile is provided; no SCRAM-SHA1/PLUS.
- `ClientStart` and `ClientFinal` state fields are private. Wire messages
  contain credential-derived material: never log or persist them. The
  server proof uses a fixed-length full byte comparison, no secret-dependent
  early exit; no compiler-level constant-time certification, zeroization,
  broad audit or TLS claim. This pure helper does not own protocol state;
  the caller must enforce exact single-use ordered challenge/completion,
  close on errors, and not replay or silently fall back.
- Requires an explicit trusted transport and server verification. Do not
  mistake SCRAM mutual proof for encryption or general MITM protection.

Actual strict ownership 3 modules/54 functions/9 structs, Mac Wang1.0.10
compiler SHA256 `2dcb5f22773f6d4a134db167619eaa9b3b5f58f4fabc22b122f50b03136f3882`;
VM/native2/2 each, including exact RFC7677 proof/signature, wrong password,
wrong signature, bad nonce, invalid identity/password, bad salt,
noncanonical padding, low/high/malformed iterations and duplicate attributes.
No database or external credentials. `wang test tests --strict -j 1` and
`wang test tests --strict --native -j 1` from this child. Pin this member
by exact reviewed source in an application v3 lock, no self-referential lock.

Canonical source: use code-visible `WangCrypto` for the root and `Scram` for optional subdir scram; built-in Crypto remains separate. Keep Git distribution identity and old tags unchanged. Mac strict retirement compiler19f2689062bb CWANG=0 ownership clean, root nine exact synthetic vector tests and SCRAM RFC7677 proof/malformed tests 2/2 actual. No new native or live database claim.
