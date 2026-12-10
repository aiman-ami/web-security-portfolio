# Day 45: JWT Algorithm Confusion with No Exposed Key, Blocked After Multiple Attempts

- Lab: JWT authentication bypass via algorithm confusion with no exposed key, attempted, not solved (Expert)

Roadmap: A04 Cryptographic Failures, mapped to PortSwigger's JWT topic. Installed Docker via apt (using Docker's official repository rather than snap, since snap's Docker package is often outdated and WSL compatibility is less reliable) to run the PortSwigger-provided `sig2n` tool.

## What I attempted

Unlike the previous algorithm confusion lab, this one exposes no public key endpoint at all, so the server's public key has to be mathematically derived instead of fetched directly. The approach:

1. Logged in, captured a session JWT, logged out, logged back in, and captured a second session JWT. Two valid tokens signed by the same real key are required as input.
2. Ran `docker run --rm -it portswigger/sig2n <token1> <token2>` in the terminal, which outputs one or more calculated candidate values of `n` (the RSA modulus), since the maths can produce more than one mathematically valid answer even though only one matches the server's real key.
3. For the candidate key output, generated a symmetric key in JWT Editor with `k` set to the Base64-encoded X.509 public key, changed `alg` to `HS256`, set `sub` to `administrator`, signed with that key, and sent the request to `/admin`.
4. Result: 401 Unauthorized, same outcome as the previous algorithm confusion lab.

## Where I got stuck

Followed the documented solution steps closely, including comparing the attempted key material carefully against what Burp's JWT Editor generated. The attack logic itself, treating the RSA public key as a shared HMAC secret to exploit a server that accepts both `RS256` and `HS256` without restriction, is understood and was correctly set up each time. The blocker both times has been getting an exact byte-for-byte match of the key material into Burp's symmetric key field, something that is hard to fully verify without a second pair of eyes or a way to directly diff the bytes against what the server expects.

- One sentence worth remembering for later: when self-studying a lab like this with no one to check work against in real time, a mismatch invisible to the eye (encoding, line endings, an extra character) can look identical to a correct answer and is very hard to rule out alone.

## Decision

Marking this lab blocked for now rather than continuing to burn time against the same wall. Plan to revisit later, possibly testing with a Linux-native approach (openssl/base64 directly in WSL rather than browser-based encoding) to remove another possible source of byte-level mismatch, and to explicitly verify each candidate key from `sig2n`'s output against `/my-account` before using it, in case the wrong candidate was being used.
