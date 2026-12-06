# Day 43: JWT Attacks, Three Labs from Unverified Signatures to a Forged Key

- Lab: JWT authentication bypass via unverified signature, solved (Apprentice)
- Lab: JWT authentication bypass via flawed signature verification, solved (Apprentice)
- Lab: JWT authentication bypass via weak signing key, solved (Practitioner)

Roadmap: A04 Cryptographic Failures, mapped to PortSwigger's JWT topic. Installed Burp's JWT Editor extension via the BApp Store and hashcat via apt, both needed for the third lab today.

## What I learned

### JWT authentication bypass via unverified signature

Logged in normally and found the session cookie was a JWT. Sent the post-login `GET /my-account` request to Repeater, then double-clicked the token's payload section to open Burp's built-in Inspector panel and view it as decoded JSON. The `sub` claim held my username, `wiener`.

Changed the request path to `/admin` and sent it, which confirmed the admin panel only loads when logged in as `administrator`. Went back to the Inspector, changed `sub` from `wiener` to `administrator`, applied the change, and sent the request again. No new signature was generated, and none was needed, the admin panel loaded anyway. The response contained the exact URL for deleting `carlos`, which solved the lab once requested.

- One sentence: if a server never actually checks the signature on a JWT, then the signature is pure decoration, and the token's claims are exactly as trustworthy as a cookie value a user is allowed to edit by hand.

### JWT authentication bypass via flawed signature verification

Same starting point: captured the session JWT, sent it to Repeater, confirmed `/admin` required the `administrator` role, and changed `sub` to `administrator` in the Inspector.

This server did check for a signature, so editing the claim alone was not enough. The difference was in the JWT header: the `alg` parameter tells the server which algorithm to use for verification, and this server trusted whatever algorithm the token claimed to use. Changed `alg` to `none`, applied the change, then manually removed the signature from the raw token in the message editor, careful to leave the trailing dot after the payload so the token kept its correct three-part structure. Sent the request, and the server accepted the token as valid despite having no signature at all, because it had been told not to verify one.

- One sentence: a verification step that lets the party being verified choose the method of verification is not a verification step, it is a suggestion, and `alg: none` is the JWT spec's own built-in way of saying "please don't check this."

### JWT authentication bypass via weak signing key

This lab's server did verify signatures properly, but it signed tokens using an extremely weak, guessable secret key, so the fix was to crack the key itself rather than bypass verification.

Installed hashcat (`sudo apt install -y hashcat`) and downloaded the wordlist of common JWT secrets linked from the lab. Captured the session JWT from the post-login request, then ran:

```
hashcat -a 0 -m 16500 <the JWT> jwt.secrets.list
```

Mode `16500` tells hashcat this is a JWT-HMAC cracking job, and `-a 0` is a straight dictionary attack, try every word in the list as the key. Hashcat found the secret almost instantly: `secret1`.

JWT signing keys for HMAC algorithms need to be Base64-encoded before use, so I encoded `secret1` into `c2VjcmV0MQ==`. In Burp's JWT Editor Keys tab, created a new symmetric key, generated a placeholder JWK, then replaced its `k` property with that Base64 string, this makes the key material match what the server is actually using to sign tokens.

Back in Repeater, opened the request's JSON Web Token tab, changed `sub` to `administrator`, then used the Sign button with "Don't modify header" selected and picked the new key. Since the key now matched the server's real secret, this produced a signature the server would accept as genuine. Sent the request and had full admin access, then hit the delete endpoint for `carlos` to solve the lab.

- One sentence: a JWT's signature only protects a token if the key behind it is actually hard to guess, a cryptographically strong verification scheme built on a weak, dictionary-crackable secret is really no stronger than having no signature check at all.

## Key takeaways

- All three labs attack the same core trust assumption, that a signed JWT can be relied on to say who the user really is, but each one breaks that assumption at a different layer: no verification at all, verification that trusts an attacker-controlled algorithm field, and verification that's technically correct but built on a secret weak enough to brute-force.
- `alg: none` and weak signing keys are both real, well-documented JWT vulnerability classes, not lab-only tricks. Any JWT implementation that reads its verification algorithm from the token itself, or that signs tokens with a short, common, or hardcoded secret, is vulnerable to the same style of attack seen here.
- Today was also the first lab needing an external cracking tool outside Burp. Hashcat's `-m 16500` mode exists specifically for JWT-HMAC hashes, worth remembering as the entry point whenever a JWT secret needs brute-forcing rather than its signature verification needing to be bypassed outright.
