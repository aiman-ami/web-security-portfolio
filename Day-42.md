# Day 42: Information Disclosure, All 5 Labs Solved, Two "Blocked" Labs Solved Manually Instead

- Lab: Information disclosure in error messages, solved (Apprentice)
- Lab: Information disclosure on debug page, solved (Apprentice)
- Lab: Source code disclosure via backup files, solved (Apprentice)
- Lab: Authentication bypass via information disclosure, solved (Apprentice)
- Lab: Information disclosure in version control history, solved (Practitioner)

Roadmap: A02 Security Misconfiguration, mapped to PortSwigger's Information Disclosure topic, now complete, 5 of 5 labs solved, none blocked.

## What I learned

### Information disclosure in error messages

Sent `GET /product?productId=1` to Repeater, then changed `productId` to a non-integer value: `GET /product?productId="example"`. The unexpected data type triggered an unhandled exception, and the server returned a full stack trace in the response instead of a generic error page. The stack trace named the exact framework and version in use: Apache Struts 2 2.3.31.

- One sentence: an application that leaks a raw stack trace to the user is handing an attacker a map of exactly which known vulnerabilities to try next.

### Information disclosure on debug page

Viewed the page's raw HTML source directly (Ctrl+U) and searched for `<!--`. Found a commented-out link: `<!-- <a href=/cgi-bin/phpinfo.php>Debug</a> -->`. The link was hidden from normal browsing by the HTML comment, but the page itself was never actually removed or protected, so visiting `/cgi-bin/phpinfo.php` directly still loaded it. That page is a standard PHP `phpinfo()` dump, and searching it for `SECRET_KEY` revealed the value directly.

- One sentence: commenting out a link only hides it from a human clicking around, it does nothing to stop a request straight to the URL underneath.
- This lab is normally solved with Burp Pro's "Find comments" engagement tool, but reading the raw page source by hand finds the exact same comment for free.

### Source code disclosure via backup files

Checked `/robots.txt` first, which explicitly listed `Disallow: /backup`, a strong hint that a `/backup` directory exists and that the site wants it to stay unindexed, not actually inaccessible. Browsing to `/backup` directly showed a directory listing containing `ProductTemplate.java.bak`. Opening that file revealed the full Java source for a database connection builder, with the Postgres password hard-coded directly in the method call.

- One sentence: `robots.txt` is a list of what a site is asking search engines to politely ignore, not a list of what is actually protected, so it is often a free map straight to the interesting stuff.
- This lab is normally solved with Burp Pro's "Discover content" tool to brute-force hidden paths, but `robots.txt` pointed at the exact same directory for free.

### Authentication bypass via information disclosure

Sent `GET /admin` to Repeater, which returned a message saying the admin panel is only reachable when logged in as an administrator, or when the request comes from the local IP. Resending the same request with the `TRACE` method instead of `GET` caused the server to echo the request back, revealing a header, `X-Custom-IP-Authorization`, that had been silently appended with my real IP address. This is the header the server actually uses to decide whether a request "came from localhost."

Set up a Match and Replace rule in Burp Proxy to add `X-Custom-IP-Authorization: 127.0.0.1` onto every outgoing request. With that header spoofed, the admin panel became reachable, and `carlos` could be deleted from inside it.

- One sentence: a security check based on a header the server adds for you is not a security check at all, since nothing stops a client from just sending that same header with a different value first.

### Information disclosure in version control history

Browsed to `/.git` and confirmed the lab was serving its own version control folder. Pulled the entire thing down with:

```
wget -r https://YOUR-LAB-ID.web-security-academy.net/.git/
```

Inside the downloaded `.git` folder, `git log --oneline` showed two commits, one titled "Remove admin password from config." Running `git show` on that commit's hash displayed the diff: the old line removed by the commit was `ADMIN_PASSWORD=ndclrd8ej5qzfawp9kfv`, replaced by a line reading it from an environment variable instead. The new config file never shows the password in plaintext, but the diff itself still does.

- One sentence: a diff is a record of change, not an erasure, so "removing" a secret from a file in a new commit does nothing to stop it from still being readable in every commit before it.

## Key takeaways

- Three of today's five labs are normally solved with Burp Suite Professional's Engagement Tools (Find comments, Discover content), but every one of them has a free manual equivalent: reading raw page source by hand, checking `robots.txt`, and using plain `wget` and `git` on an exposed `.git` folder. "Blocked, requires Pro" is worth double-checking before accepting it, since Pro is often just automating something doable by hand.
- Information disclosure as a category is really one idea repeated in five different shapes: the application reveals something internal, whether that is a stack trace, a hidden debug link, a stray backup file, an auto-added header, or old version control history, that was never meant to be visible, and that leftover visibility becomes the whole exploit.
- A server-side security decision should never rely on something the client can influence or that is handed back to the client in the first place, whether that is a verbose error message, a debug endpoint, a backup file sitting in a predictable location, or a header the server itself appended.

## The flow, step by step, for memory (not the code itself)

1. **I need to look at what the application accidentally hands back, not just what it intends to show me.** Error messages, comments, headers, and leftover files are all unintentional output, and unintentional output is exactly where secrets hide.

2. **I need to try the free, manual version of a technique before assuming a tool's Pro feature is required.** Automated discovery tools exist to save time doing something a human can still do by hand: reading source, checking a few predictable paths, grepping through text.

3. **I need to remember that removing something from the current version of a file does not remove it from history.** Git, backups, and comments all preserve a trail, and the trail is often just as exploitable as the live page.

**The whole shape, in one line:** check what the application reveals by accident → try the manual route before assuming a lab is blocked → remember old versions, comments and backups keep secrets alive even after they're "removed."
