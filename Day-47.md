# Day 47: Business Logic Vulnerabilities, Five Labs on Trusting the Wrong Thing

- Lab: Excessive trust in client-side controls, solved (Apprentice)
- Lab: High-level logic vulnerability, solved (Apprentice)
- Lab: Inconsistent security controls, solved (Apprentice)
- Lab: Flawed enforcement of business rules, solved (Apprentice)
- Lab: Low-level logic flaw, solved (Practitioner)

Roadmap: A04 Insecure Design, mapped to PortSwigger's Business Logic Vulnerabilities topic. Every lab today shares one theme: the server trusted something it had no business trusting, a price, a quantity, an email domain, a coupon state, or raw integer math.

## What I learned

### Excessive trust in client-side controls

The purchasing flow sent the item's price as a plain `price` parameter in the `POST /cart` request, meaning the price shown on the page was only ever a suggestion, never actually enforced server-side. Sent that request to Repeater, changed the price to an arbitrary low value, and the cart accepted it without question. Bought the leather jacket for whatever price I chose.

- One sentence: if a price, quantity, or any other value central to a transaction is sent from the client rather than recalculated server-side, the client is free to lie about it, since nothing on the server ever double-checks.

### High-level logic vulnerability

Same underlying trust problem, but through quantity rather than price. The cart let the `quantity` parameter go negative, something that should be mathematically meaningless for a shopping cart, and the server happily subtracted that negative quantity's cost from the running total. Added a negative quantity of a cheap item large enough to drag the total down below my remaining store credit, then added the leather jacket on top and still came in under budget.

- One sentence: a field that is only ever expected to be positive in normal use often has no actual validation enforcing that assumption, and negative numbers can flow straight through arithmetic meant only for positive ones.

### Inconsistent security controls

The `/admin` panel wasn't secured by any real access control, it was restricted by convention: an error message revealed that `DontWannaCry` employees specifically were meant to have access, implying some check somewhere just looks at the email domain. Registered a new account with an email ending in the lab's own exploit-server domain, confirmed it through the lab's email client, then simply edited my account's email address afterward to end in `@dontwannacry.com`, no actual verification tying the account to a real employee. The admin panel opened immediately. Tried this manually since Burp's "Discover content" tool used in the official solution is Pro-only; `/admin` is predictable enough to just visit directly.

- One sentence: restricting a feature based on an easily-user-editable value like an email address, rather than a real verified identity or role, is a check in name only.

### Flawed enforcement of business rules

Two separate coupon codes, `NEWCUST5` and `SIGNUP30`, each worked exactly once in a row, the system correctly rejected reapplying the same code twice consecutively. But that check only looked at whether the *same* code had just been used, not whether a code had been used at all this session. Alternating between the two codes repeatedly slipped past that narrow check entirely, stacking discounts far beyond what either coupon was meant to allow on its own, enough to bring the jacket under my remaining store credit.

- One sentence: a rule that blocks one specific repeated action, reusing the exact same code twice, is not the same as a rule that blocks the underlying abuse, reusing any discount repeatedly, and attackers only need to find the gap between the two.

### Low-level logic flaw

The quantity field was capped at two digits per request, so no single request could push the price low enough to afford the jacket directly. But the server computed the running total by repeatedly adding the price in cents, with no overflow protection on that integer. Sent enough requests to push the cumulative price past the maximum 32-bit signed integer value (2,147,483,647), causing it to wrap around to a large negative number. Did this manually, request by request, fine-tuning both the jacket quantity (47) and a second item's quantity to land the overflowed total between $0 and my $100 credit, then completed the order.

- One sentence: integer overflow isn't just an abstract computer-science concept, it's a directly exploitable business logic bug whenever a price or count is accumulated without any upper bound check, and watching the number visibly wrap around to negative while refreshing the cart makes that concrete in a way reading about it never would.

## Key takeaways

- Business logic vulnerabilities don't look like traditional injection bugs, there's no malicious payload, no special character, nothing a scanner would flag. Every exploit today was just ordinary, well-formed input used in a sequence or combination the developers never anticipated.
- The recurring failure pattern across all five labs: the server enforces a narrow rule (don't reuse this exact coupon twice, don't set a visibly nonsensical negative quantity) instead of the actual intended rule (don't let discounts stack past a limit, don't let the total go negative). Finding the gap between what's checked and what's actually meant to be protected is the whole skill.
- This topic feels like the most directly transferable to real bug bounty hunting so far. Price manipulation, discount stacking, and inconsistent access checks based on a spoofable value like an email domain are all extremely common real-world findings, not just academic lab setups.
