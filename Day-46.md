# Day 46: SSRF, Five Labs Solved, Two Blocked by Burp Collaborator

- Lab: Basic SSRF against the local server, solved (Apprentice)
- Lab: Basic SSRF against another back-end system, solved (Apprentice)
- Lab: SSRF with blacklist-based input filter, solved (Practitioner)
- Lab: SSRF with filter bypass via open redirection vulnerability, solved (Practitioner)
- Lab: SSRF with whitelist-based input filter, solved (Expert)
- Lab: Blind SSRF with out-of-band detection, blocked, requires Burp Suite Professional (Practitioner)
- Lab: Blind SSRF with Shellshock exploitation, blocked, requires Burp Suite Professional (Expert)

Roadmap: SSRF, no longer its own entry in the OWASP Top 10 2025 but still a core PortSwigger topic. First day where every blocked lab is blocked for the exact same underlying reason: Burp Collaborator is a genuine Professional-only feature, not a Pro shortcut over something doable manually, unlike the Information Disclosure labs from Day 42.

## What I learned

### Basic SSRF against the local server

The stock check feature fetches whatever URL is given in the `stockApi` parameter. Changed that URL directly to `http://localhost/admin` in Burp Repeater, which returned the admin interface, something not reachable by browsing to `/admin` directly in the browser. The admin page's own HTML contained the exact delete URL for `carlos`, submitted through the same `stockApi` parameter to complete the attack.

- One sentence: if a server-side feature fetches a URL on the user's behalf, that feature can reach anywhere the server itself can reach, including internal admin pages never meant to be public.

### Basic SSRF against another back-end system

Same stock check feature, but this time the real admin interface lives on an internal `192.168.0.X` network the browser can't reach directly, only the vulnerable server can. Used Burp Intruder to automate guessing: set `stockApi` to `http://192.168.0.1:8080/admin`, marked the final IP octet as the attack position, and ran a Numbers payload from 1 to 255. Sorting results by status code found exactly one `200` response, revealing the real internal admin host, then repeated the same delete request against it.

- One sentence: SSRF isn't limited to localhost, a vulnerable server can be turned into a scanning tool against its own internal network, discovering infrastructure an external attacker would never otherwise see.

### SSRF with blacklist-based input filter

This server actively blocked obvious SSRF attempts, but a blacklist only blocks what it explicitly recognizes. `http://127.0.0.1/` was blocked, but `http://127.1/` (a valid shorthand for the same loopback address) was not, since the blacklist was likely just string-matching for the literal text `127.0.0.1`. Once past that, `/admin` in the path was also blocked by name, bypassed by double-URL-encoding the letter "a" to `%2561`, which decodes to "a" only after the filter has already checked the raw string, late enough to slip through.

- One sentence: a blacklist that checks for a literal pattern is only as strong as its list, any equivalent-but-differently-written form of the same thing, an alternate IP format, a differently encoded character, routes straight around it.

### SSRF with filter bypass via open redirection vulnerability

Here the stock checker refused to fetch any host except the application's own, no blacklist dodge available directly. But the site had a separate, unrelated bug: a `path` parameter used to build a redirect's `Location` header, an open redirect, accepted any URL to forward to. Fed the stock checker a URL on the trusted host that itself redirected onward to the real internal target: `/product/nextProduct?path=http://192.168.0.12:8080/admin`. The stock checker happily followed the redirect past its own host-restriction, landing on the internal admin page anyway.

- One sentence: two separately low-looking bugs, a restrictive SSRF filter and an unrelated open redirect, can combine into one complete exploit chain that neither bug alone would have allowed.

### SSRF with whitelist-based input filter (Expert)

This was the strictest defense yet: the server extracts the hostname from the given URL and checks it directly against an allowed list, not just scanning raw text like a blacklist. The trick here exploited how URL parsers handle embedded credentials: `http://username@stock.weliketoshop.net/` is valid syntax where `stock.weliketoshop.net` is the real host and `username@` is just an authentication prefix the browser/server strips before connecting. Appending a `#` after the username broke the URL outright, since `#` starts a URL fragment and would normally cut the host off entirely, but double-URL-encoding it to `%2523` slipped it past the filter's host-extraction logic while still confusing the actual connection code underneath, producing an Internal Server Error that confirmed the server tried connecting to "username" itself rather than the real host. From there, crafting `http://localhost:80%2523@stock.weliketoshop.net/admin/delete?username=carlos` made the filter see and approve the trusted hostname, while the real underlying request went to `localhost` instead.

- One sentence: validating a hostname against a whitelist only works if the validation code and the actual connection code parse the URL identically, any difference in how the two interpret a malformed or encoded URL opens a gap between what's approved and what's actually requested.

## Key takeaways

- Every anti-SSRF defense in this topic failed for the same underlying reason: the code deciding whether a URL is safe parsed it differently than the code that actually made the request. A blacklist checks raw text, a whitelist checks an extracted hostname, but in every case there was a way to write the same destination that looked different enough to slip past the check while still resolving to the real target during the actual connection.
- SSRF chains well with other bugs. The open redirect lab was a reminder that a vulnerability dismissed as low-severity on its own, a redirect endpoint, can become a critical access-control bypass once combined with something else that trusts it.
- The two blocked labs this week were a cleaner case than earlier Information Disclosure blocks: Burp Collaborator is a genuinely Professional-exclusive feature with no manual equivalent inside this lab environment, since the lab firewall specifically restricts outbound traffic to Collaborator's own server, closing off any DIY webhook-based workaround.
