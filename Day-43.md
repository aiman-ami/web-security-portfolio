# Day 43: JWT Attacks, Two Authentication Bypasses via Broken Signature Handling

- Lab: JWT authentication bypass via unverified signature, solved (Apprentice)
- Lab: JWT authentication bypass via flawed signature verification, solved (Apprentice)

Roadmap: A04 Cryptographic Failures, mapped to PortSwigger's JWT topic. Also installed Burp's JWT Editor extension via the BApp Store, needed for later labs in this topic involving key generation and signing, not required for either lab solved today.

## What I learned

### JWT authentication bypass via unverified signature

Logged in normally and found the session cookie was a JWT. Sent the post-login `GET /my-account` request to Repeater, then double-clicked the token's payload section to open Burp's built-in Inspector panel and view it as decoded JSON. The `sub` claim held my username, `wiener`.

Changed the request path to `/admin` and sent it, which confirmed the admin panel only loads when logged in as `administrator`. Went back to the Inspector, changed `sub` from `wiener` to `administrator`, applied the change, and sent the request again. No new signature was generated, and none was needed, the admin panel loaded anyway. The response contained the exact URL for deleting `carlos`, which solved the lab once requested.

- One sentence: if a server never actually checks the signature on a JWT, then the signature is pure decoration, and the token's claims are exactly as trustworthy as a cookie value a user is allowed to edit by hand.

### JWT authentication bypass via flawed signature verification

Same starting point as the previous lab: captured the session JWT, sent it to Repeater, and confirmed `/admin` required the `administrator` role. Opened the Inspector and changed the `sub` claim to `administrator` the same way as before.

This server did check for a signature, so editing the claim alone was not enough. The difference was in the JWT header: the `alg` parameter tells the server which algorithm to use for verification, and this server trusted whatever algorithm the token claimed to use. Changed `alg` to `none`, applied the change, then manually removed the signature from the raw token in the message editor, careful to leave the trailing dot after the payload so the token kept its correct three-part structure. Sent the request, and the server accepted the token as valid despite having no signature at all, because it had been told not to verify one.

- One sentence: a verification step that lets the party being verified choose the method of verification is not a verification step, it is a suggestion, and `alg: none` is the JWT spec's own built-in way of saying "please don't check this."

## Key takeaways

- Both labs look identical from the outside, same login, same `/admin` target, same claim edit, but they exploit two different failures: one server never checked a signature at all, the other server checked for one but let the token itself declare that no checking was needed. Telling these apart means actually testing what the server verifies, not just assuming "it has a signature" means "it is protected."
- `alg: none` is a specific, well-documented JWT vulnerability class, not a one-off trick for this lab. Any JWT library or handwritten verification logic that reads the algorithm from the token's own header, rather than enforcing a fixed expected algorithm server-side, is vulnerable to the exact same bypass.
- Burp's Inspector panel was enough for both of today's labs since neither required generating a valid signature, only removing one or sending claims unsigned. The JWT Editor extension becomes necessary once a lab requires actually forging a signed token, which is coming up next in this topic.
