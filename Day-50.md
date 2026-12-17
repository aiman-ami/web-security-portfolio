# Day 50: Encryption Oracle and Email Parser Discrepancy, Two Expert-Tier Wins

- Lab: Authentication bypass via encryption oracle, solved (Practitioner)
- Lab: Bypassing access controls using email address parsing discrepancies, solved (Expert)

## What I learned

### Authentication bypass via encryption oracle

The server reuses the same AES encryption/decryption logic for two unrelated purposes: encrypting arbitrary user input (the `email` parameter in a comment form) into a `notification` cookie, and encrypting the `stay-logged-in` session cookie. This meant the comment form was unintentionally acting as both an encryption oracle (give it plaintext, get ciphertext back) and, through the error-reflecting `notification` cookie, a decryption oracle (give it ciphertext, get plaintext back).

Used the decrypt oracle first: pasted the real `stay-logged-in` ciphertext into the `notification` cookie and sent it, which revealed the plaintext format `username:timestamp`. Then used the encrypt oracle to produce a ciphertext for `administrator:<the real timestamp>`, except every encrypted value automatically got a 23-character `"Invalid email address: "` prefix baked in ahead of it, since that's the literal error message template the cookie gets embedded into.

Since AES is a block cipher operating in fixed 16-byte chunks, removing exactly 23 bytes from the front of the ciphertext to strip that prefix broke decryption, 23 isn't a multiple of 16. Fixed this by re-encrypting with 9 filler characters added to the front of the intended value, making the total removable prefix 32 bytes, a clean multiple of 16. After trimming those 32 bytes, decrypting gave back a clean `administrator:<timestamp>` string with no prefix contamination. Took that final ciphertext, dropped it into the `stay-logged-in` cookie on a fresh request (with `session` deleted entirely), and was logged in as `administrator`.

This lab required manually converting ciphertext between URL encoding, Base64, and raw hex multiple times, trimming a precise number of bytes at several points, and rebuilding the cookie each time, all through Burp's Decoder with a chained recipe (URL Decode → Base64 Decode → inspect in Hex → trim bytes → ASCII hex Decode → Base64 Encode → URL Encode). Hit real friction with Decoder's newer step-based UI, including the "+" to space" conversion silently corrupting Base64 input, and eventually needed outside help to get the final byte-trimming and re-encoding step correct after repeated manual attempts didn't line up cleanly. The underlying attack logic, treating the same crypto function as both an oracle for encrypting and decrypting attacker-chosen data, was understood and driven independently throughout.

- One sentence: any feature that encrypts user-controlled input and any feature that decrypts and reflects data back are each individually reasonable, but if they share the same key and algorithm, together they form a complete oracle that lets an attacker encrypt or decrypt anything they want, including data they were never supposed to see or produce.

### Bypassing access controls using email address parsing discrepancies

Registration enforced a domain restriction: email addresses had to end in `@ginandjuice.shop`. Tried wrapping part of the address in standard "encoded-word" syntax (`=?iso-8859-1?q?...?=` and `=?utf-8?q?...?=`), both got explicitly detected and blocked, confirming the server actively watches for that specific encoding trick. Tried the same approach using UTF-7 encoding instead, `=?utf-7?q?...?=`, and it passed through completely undetected.

This worked because two different pieces of code look at the email address for two different purposes, and they don't parse encoded-word syntax the same way. The validation check apparently doesn't recognize UTF-7 as a form of encoding worth decoding before checking the domain, so it just sees the literal `@ginandjuice.shop` text sitting at the end and approves it. But the actual mail-sending code does decode UTF-7, so it ends up sending the confirmation email to a completely different address hidden inside the encoded portion. Built an email as `=?utf-7?q?attacker&AEA-[exploit-server-id]&ACA-?=@ginandjuice.shop`, where `&AEA-` and `&ACA-` are UTF-7 encodings of `@` and a space. The validator saw an approved domain at the end and let it through; the mail system decoded it and actually sent the confirmation to `attacker@[exploit-server-id]`, landing in my own inbox. Confirmed the account and gained access, which included the admin panel to delete `carlos`.

- One sentence: when two different systems parse the same piece of data (an email address) for two different jobs (validating a domain vs. actually sending mail), any encoding format one system understands and the other doesn't creates a gap where what's checked and what's actually acted on can diverge completely.

## Key takeaways

- Both labs today exploited the same deeper idea as the SSRF whitelist lab from last month: a security check is only as good as whether it parses input exactly the same way as the code that actually acts on that input. Here it wasn't a URL parser mismatch, it was an encoding-format mismatch, but the underlying principle (different parsers interpreting the same bytes differently) is identical.
- The encryption oracle lab was the first time this project needed outside help to get past a specific technical step, manually chaining several encode/decode/byte-trim operations correctly in Burp Decoder. The conceptual attack (same crypto function used for two incompatible purposes) was understood and driven throughout; the blocker was purely mechanical, precise byte counting and tool UI friction, not a gap in understanding the vulnerability itself.
- UTF-7 as a bypass vector is a good reminder that encoding formats don't go away just because they're obscure or rarely used, any parser that silently supports a legacy encoding format is a potential gap if the corresponding validator doesn't also support, and therefore check inside, that same format.
