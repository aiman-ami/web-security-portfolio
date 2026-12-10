# Day 45: Algorithm Confusion Labs, Both Blocked

- Lab: JWT authentication bypass via algorithm confusion, attempted, not solved (Expert) — carried over from Day 44
- Lab: JWT authentication bypass via algorithm confusion with no exposed key, attempted, not solved (Expert)

Roadmap: A04 Cryptographic Failures, mapped to PortSwigger's JWT topic. Installed Docker via apt (official Docker repository, not snap) in WSL to run `portswigger/sig2n` for the second lab.

## What I attempted

**Algorithm confusion (Day 44 carryover):** the server exposes its RSA public key at `/jwks.json`. The approach was to fetch that key, convert it to PEM, Base64-encode it, and use it as the `k` value of a symmetric key to forge an `HS256`-signed token, exploiting a server that accepts both `RS256` and `HS256` without restriction. Repeated attempts at encoding the PEM key correctly, including trying a browser console workaround to avoid Windows-style line endings corrupting the Base64 string, still resulted in a 401 Unauthorized.

**Algorithm confusion with no exposed key:** this variant has no public key endpoint at all, so the key has to be mathematically derived. Captured two valid session JWTs, ran `docker run --rm -it portswigger/sig2n <token1> <token2>`, which outputs one or more candidate values. The first candidate key was accepted by JWT Editor without error, but still produced a 401 on the forged `/admin` request. The second candidate key was rejected outright by JWT Editor as an invalid key when pasted into the `k` field, likely due to encoding mismatch (standard Base64 vs. Base64URL) or an accidental copy of the wrong value, not yet confirmed which.

## Where I got stuck

Both labs hinge on getting an exact, byte-for-byte correct copy of RSA key material into a JWT Editor symmetric key. The attack logic itself, treating an RSA public key as a shared HMAC secret, is understood correctly in both cases. The actual blocker has been verifying that the key material transcribed into Burp matches the server's real key exactly, something very hard to confirm alone without a second pair of eyes or a reliable way to diff the raw bytes.

- One sentence worth remembering for later: self-studying a lab like this with no one to check work against in real time means an invisible byte-level mismatch, encoding, line endings, or a mis-copied value, can look identical to a correct answer and is genuinely hard to rule out solo.

## Decision

Marking both algorithm confusion labs blocked for now rather than continuing to burn time against the same class of problem. Plan to revisit later with a Linux-native approach (openssl/base64 directly in WSL instead of browser-based encoding) to remove one likely source of mismatch, and to double check Base64 vs. Base64URL encoding specifically before re-attempting.
