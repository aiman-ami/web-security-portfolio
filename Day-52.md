# Day 52

**Focus:** Phase 2A, How the web works (HTML, CSS and JS basics; Same-Origin Policy)

## Summary

Today was a hands-on session using only public example sites (example.com and example.org). No program was tested. The Hack The Box scope questions are still awaiting a reply.

## Bullet 1: How a browser turns a page into what I see (completed)

1. Opened View page source on example.com. The source showed a single English paragraph, a style block and a script tag pointing to /s.js.
2. Used Inspect to edit the paragraph text. The change appeared on screen but disappeared after a refresh, which confirmed that Inspect edits change only the browser's local copy and never reach the server.
3. Observed a difference between the page source (what the server sent) and the page as displayed (what the browser holds after JavaScript has run). The displayed page contained five extra language paragraphs and a link that were not in the source.
4. Opened /s.js directly and confirmed it added those paragraphs using insertAdjacentHTML, and reordered them according to navigator.languages.

## Source and sink tracing

- A source is where outside data can enter a page (for example location, document.cookie, document.referrer).
- A sink is where text becomes live HTML or code (for example innerHTML, insertAdjacentHTML).
- DOM-based XSS requires data to travel from a source to a sink without sanitization.
- In /s.js, the sink insertAdjacentHTML is used, but all inserted text is written inside the script itself. A search for "location" returned 0 matches. The only input read is navigator.languages, which an attacker cannot control. Conclusion: no DOM XSS in this script.
- Limitation: searching for "location" alone is not a complete source check. On a larger site, cookie and referrer sources must also be searched.

## Bullet 2: Same-Origin Policy and CORS (in progress)

- An origin is the combination of scheme, host and port. location.origin on example.com returned https://example.com.
- A same-origin request (fetch('/s.js')) returned status 200 and could be read by the page.
- A cross-origin request from example.com to https://example.org was blocked by the browser with the message "No 'Access-Control-Allow-Origin' header is present on the requested resource".
- The Network panel line for the blocked request still showed a 200 response. The request was sent and answered, but the browser refused to give the response to the page's JavaScript.
- Conclusion: the Same-Origin Policy restricts reading cross-origin responses, not sending requests. CORS is the mechanism a server uses to allow specific origins to read its responses on purpose.
- Security relevance: a CORS configuration that allows too many origins on a page with private data is a recognised access control weakness.

## Not yet done

- Inspect the Access-Control response headers in the Network tab.
- Remaining 2A bullets: forms, logins, sessions and cookies; authentication flows (password reset, JWT, OAuth).

## Next session

- Continue Bullet 2 with CORS headers in the Network tab, then the PortSwigger CORS topic at concept level.
- Check for a reply from Hack The Box.
- No testing of any bug bounty program until scope and account rules are confirmed.
