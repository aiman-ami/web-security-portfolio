# Day 53

**Focus:** Phase 2A, How the web works (cookies and sessions); planning what to study next

## Summary

Today covered cookies and sessions using my own account on portswigger.net. No bug bounty program was tested. As of Monday evening there was no reply from Hack The Box to the scope email sent on Day 51, so testing remains on hold.

## Planning decisions

- Priority for the coming sessions is material that helps toward a first valid report, instead of finishing every remaining Phase 2 topic first.
- Insecure deserialization labs (Software or Data Integrity Failures) are deferred. Most are Practitioner or Expert level and are unlikely to apply to a first VDP report.
- Planned order: finish 2A (cookies, sessions, authentication flows), then Phase 3 report writing, then recon basics.

## CORS follow-up (unresolved)

The plan was to inspect the Access-Control response headers in the Network tab for a cross-origin fetch from example.com to example.org. The Network tab list stayed empty after several attempts, including after reopening it and checking for a timeline selection. The cause was not identified. The console error from Day 52 already demonstrated the blocked cross-origin read, so this is a tooling issue and not a gap in understanding. It can be retried later.

## Cookies and sessions on portswigger.net

Method: compare the cookie list in DevTools (Application tab, Cookies) before login, after login and after logout. Names only were recorded. No values were copied.

1. Sorting by the HttpOnly column separated cookies hidden from JavaScript from those that are readable.
2. document.cookie did not list the HttpOnly cookies, which confirmed that the HttpOnly flag hides a cookie from scripts.
3. Cookie names alone were misleading. Two initial guesses about which cookie was the login cookie were wrong. A cookie named like a user or verification identifier remained after logout, and a cookie named SessionId kept the same leading characters across login.

## Other cookie observations

- Some cookies appear to belong to bot protection (a Cloudflare cookie) and marketing analytics (HubSpot-style names). This is inferred from names and was not verified.
- A bot protection cookie had HttpOnly and Secure set and SameSite set to None.
- A session identifier that does not change at login can be a weakness, but only if the application also uses that value to authenticate. Here the login cookie is separate, so this is not a finding. Comparing only a few leading characters is also not sufficient evidence.

## Key lessons

- A cookie's name does not reveal its job. A before and after comparison across login and logout does.
- Cookie flags to check: HttpOnly (hidden from JavaScript), Secure (https only), SameSite (cross-site sending).
- Many programs list missing cookie flags as ineligible without real impact, so the program policy must be checked before reporting anything of this kind.

## Not yet done

- Bullet 3 remainder: the sequence from clicking login to the logged-in page.
- Bullet 4: authentication flows (password reset, JWT, OAuth).
- Check for a reply from Hack The Box. If there is none by Friday, send one short follow-up.
