# Day 44: JWT Header Injection Attacks, Three Different Ways to Smuggle in a Trusted Key

- Lab: JWT authentication bypass via jwk header injection, solved (Practitioner)
- Lab: JWT authentication bypass via jku header injection, solved (Practitioner)
- Lab: JWT authentication bypass via kid header path traversal, solved (Practitioner)

Roadmap: A04 Cryptographic Failures, mapped to PortSwigger's JWT topic. Fourth lab of the day, JWT authentication bypass via algorithm confusion (Expert), attempted but not yet solved, continuing next session.

## What I learned

All three of today's labs share one underlying idea: a JWT header can contain information about which key to use for verification, and if the server trusts that information without question, an attacker can simply supply their own key and tell the server to trust it.

### JWT authentication bypass via jwk header injection

The `jwk` header parameter lets a token embed its own public verification key directly, intended for cases where the key isn't already known to the verifier. Generated a new RSA key pair in Burp's JWT Editor Keys tab. In Repeater's JSON Web Token tab, changed `sub` to `administrator`, then used the extension's **Attack → Embedded JWK** option instead of a manual Sign, which automatically added a `jwk` parameter to the header containing my new public key and signed the token with the matching private key. Since the server only checked that *a* signature was present and valid for *some* key, and never checked whether that key actually belonged to it, the forged token was accepted.

- One sentence: embedding the verification key inside the thing being verified is backwards, a signature only proves anything if the key used to check it comes from somewhere the verifier already trusts, not from the token itself.

### JWT authentication bypass via jku header injection

The `jku` header parameter points to a URL where the server can fetch a JWK Set to verify the token, used when keys are hosted externally rather than embedded. This lab's server fetched whatever URL `jku` pointed to without checking that the domain was trusted. Generated an RSA key pair, then used the lab's exploit server to host a JWK Set containing only my key's public half. Edited the JWT header to set `kid` to match my key's ID and added a `jku` parameter pointing at my hosted JWK Set, changed `sub` to `administrator`, and signed with my key. The server followed the `jku` URL, fetched my attacker-hosted key, and used it to "verify" a token I had signed myself.

- One sentence: trusting a URL supplied inside an unauthenticated token to tell you where to fetch your own trust anchor is the same mistake as `jwk` injection, just one network hop removed.

### JWT authentication bypass via kid header path traversal

The `kid` header parameter is meant to tell the server which key, by ID, to use from its own key store, normally safe since it's just a lookup key. This server used `kid` directly as a filesystem path without sanitizing it, so a path traversal sequence could point it at an arbitrary file on disk instead of a real key. Set `kid` to `../../../../../../../dev/null`, a predictable file guaranteed to contain nothing. Generated a symmetric key in JWT Editor with `k` set to an empty string, matching what `/dev/null` would be read as, and signed the token with that key. The server read `/dev/null` as the "key," which is effectively an empty string, which matched exactly what I'd signed with.

- One sentence: any header value used to construct a filesystem path without validation is a path traversal vector, even one that looks like a harmless internal identifier rather than user input.

## Key takeaways

- `jwk`, `jku`, and `kid` are three different JWT header mechanisms for telling a server where to find a verification key, and all three fail the same way when the server trusts the header's claim about key location instead of only ever using keys from a source it controls and already trusts.
- The common thread across the whole JWT topic so far: a signature is only as trustworthy as the process used to decide which key verifies it. Every lab this week, unverified signatures, `alg: none`, weak secrets, and now header-based key injection, has really been the same failure wearing a different hat.
- Ran into a real debugging situation today with the algorithm confusion lab: multiple symmetric keys end up sitting in the JWT Editor Keys tab across a session (one per lab), and it's easy to accidentally sign with the wrong one if they aren't clearly distinguishable. Worth checking the Keys tab carefully before assuming a Base64 encoding or copy step is the problem.
