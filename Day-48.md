# Day 48: Business Logic Vulnerabilities Continued, Four Labs on Trust in the Wrong Places

- Lab: Inconsistent handling of exceptional input, solved (Practitioner)
- Lab: Weak isolation on dual-use endpoint, solved (Practitioner)
- Lab: Insufficient workflow validation, solved (Practitioner)
- Lab: Authentication bypass via flawed state machine, solved (Practitioner)
- Lab: Infinite money logic flaw, attempted, not solved (Practitioner), stuck on selecting multiple requests in Burp's macro recorder, not actually a Pro-only limitation

## What I learned

### Inconsistent handling of exceptional input

A direct continuation of yesterday's email-domain trust issue, but this time exploiting how the server handles an input that's simply too long rather than a double-`@` trick. Registered an account with an email address built as 238 filler characters followed by `@dontwannacry.com.<my-exploit-server-domain>`, chosen specifically so the string `@dontwannacry.com` landed exactly on character 255. The server's database or validation layer silently truncated the stored email at 255 characters, cutting off everything after `.com`, leaving an email address that reads as a legitimate `@dontwannacry.com` address even though the real domain, the part that actually controls mail delivery, was chopped away. The confirmation email still arrived because the full, untruncated address was used for actually sending mail, only the stored, checked version got cut short.

- One sentence: truncating a value for storage or display without re-validating the truncated result against the rule it's supposed to satisfy can accidentally manufacture a value that passes a check it was never meant to pass.

### Weak isolation on dual-use endpoint

The password-change endpoint was built to serve two different purposes without properly separating them: changing your own password while logged in, and resetting any password given a `username` parameter, both through the same `POST /my-account/change-password` request. Removing the `current-password` parameter entirely bypassed the "prove you know your own password" check completely, and setting `username=administrator` meant that missing check now applied to resetting someone else's password. Logged out, logged back in as `administrator` with the password I'd just set.

- One sentence: a single endpoint that handles both "edit yourself" and "edit someone specified by a parameter" is dangerous unless every code path genuinely re-verifies identity and authorization for the target user, not just the identity of whoever is making the request.

### Insufficient workflow validation

The checkout process had two separate steps that should have been tightly bound together: `POST /cart/checkout`, which is supposed to deduct store credit, and the resulting `GET /cart/order-confirmation?order-confirmed=true` redirect, which finalizes the order. The server trusted that reaching the confirmation page meant the deduction had actually happened. Replayed the confirmation request directly in Repeater without an actual prior checkout having occurred for the jacket, and the order completed in full, no money ever deducted.

- One sentence: if completing step two of a workflow doesn't actually verify that step one genuinely happened, revisiting step two on its own skips the entire point of step one.

### Authentication bypass via flawed state machine

Login here was a two-step sequence: `POST /login`, followed by a separate `GET /role-selector` request where the user picks their role before landing on the home page. Using Burp's intercept, forwarded the login request normally, then simply dropped the role-selector request entirely instead of letting it complete. With that step skipped, the application defaulted silently to the `administrator` role rather than failing closed, landing me straight into the admin panel.

- One sentence: a multi-step process that assumes every step will always execute in order is a state machine with an undefined, and often insecure, default for whatever happens if a step is skipped, and defaulting to the most privileged state rather than the least is a serious design mistake.

## Where I got stuck

The infinite money lab requires chaining five requests, cart, coupon, checkout, order confirmation, and gift card redemption, into a single Burp macro so a session handling rule can replay the whole sequence automatically. Could not get the macro recorder to let me select more than one request in the list at once to build that sequence. Worth retrying with Ctrl+click for multi-select, since session handling rules and macros are a genuine Community Edition feature, not something actually gated behind Pro, unlike this week's Collaborator-based blocks.

## Key takeaways

- Today's theme shifted slightly from yesterday's "the client can lie about values" to "the server assumes steps happen in a fixed order, or that one request implies another already succeeded." Both are business logic failures, but the workflow-sequencing kind requires thinking about a process as a whole graph of states rather than checking any single request in isolation.
- The email truncation bug is a good reminder that data truncation is itself a security-relevant event, not just a cosmetic display issue, whenever a truncated value is later compared against a rule, the comparison needs to happen on the truncated result, not an assumption about the original input.
- Defaulting to a privileged state when a step is skipped, rather than failing closed, is a pattern worth watching for specifically in any multi-step flow, login, checkout, permission selection, going forward.
