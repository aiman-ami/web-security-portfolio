# Day 49: Infinite Money Solved, Encryption Oracle Attempted

- Lab: Infinite money logic flaw, solved (Practitioner)
- Lab: Authentication bypass via encryption oracle, attempted, not solved, ongoing (Practitioner)

## What I learned

### Infinite money logic flaw

The core flaw: buying a $10 gift card at a 30% discount (from the `SIGNUP30` newsletter coupon) costs $7, but redeeming that gift card adds the full $10 to store credit, a flat $3 profit per cycle, repeatable indefinitely. Automating this required chaining five separate requests, add to cart, apply coupon, checkout, read the order confirmation page for the generated gift card code, then redeem that code, into a single Burp macro via a session handling rule.

Needed Shift+click rather than Ctrl+click to select the five consecutive requests in the Macro Recorder, Ctrl+click wasn't registering multiple selections correctly in this setup. Configured the macro to extract the gift card code from the order confirmation response and feed it automatically into the redemption request's `gift-card` parameter.

To actually trigger the macro, sent a harmless, parameter-free request (`GET /my-account`) to Burp Intruder, and since it had no existing parameters to use as a payload position, manually highlighted a throwaway character in a header and clicked "Add §" to create one. Used Null payloads, since the payload content itself doesn't matter, the point is purely to fire the request (and therefore the attached session-handling macro) repeatedly. Didn't need the exact request count the solution specified, just enough repetitions to cross the jacket's price threshold.

- One sentence: automating a multi-step exploit doesn't require every individual piece of a tool's UI to behave exactly like a tutorial screenshot, Shift+click instead of Ctrl+click, and a different repeat count, both worked fine because the underlying logic being automated was unchanged.

## Where I got stuck

Attempted the encryption oracle lab, which exploits reusing the same encryption/decryption logic for two different purposes: encrypting user input into a `notification` cookie that reflects error messages, and encrypting/decrypting the `stay-logged-in` session cookie with the exact same key and algorithm. The intended attack uses the first as a decryption oracle for the second.

Got stuck earlier than the core logic: when manually replacing the `notification` cookie value in a Repeater request with the `stay-logged-in` cookie's ciphertext, the request kept silently reverting back to its original cookie value the moment it was sent, before the server even saw the edit. This is Burp Repeater's built-in cookie jar feature automatically overwriting manually edited cookie headers with whatever it has stored, based on prior responses for that host. Not yet resolved; next attempt should start by disabling "use cookie jar" for this specific Repeater tab before touching the cookie values at all.

- One sentence worth remembering for later: before concluding an edit in Burp isn't taking effect, check whether Repeater's cookie jar or session handling rules are silently overwriting that exact field, since Burp's automatic session management can fight directly against manual testing on the same request.
