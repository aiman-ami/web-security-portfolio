# Day 51

**Date:** 18 December 2026
**Focus:** Choosing a first HackerOne VDP and learning to read its scope and rules (no testing today)

## Summary

Today was a reading and decision session only. No target was tested. The aim was to learn how to evaluate a vulnerability disclosure program before touching anything.

## Steps taken on HackerOne

1. Opened Opportunities and filtered by Program type: Response (this is HackerOne's label for VDPs, which do not pay bounties).
2. Added the Gold standard (safe harbor) and Triaged by H1 features, which left 82 programs.
3. Added the Domain asset type, which left 54 programs.
4. Sorted by newest programs and removed banks, insurers, payment companies, government programs, medical device companies and large consumer brands. The reason was stricter rules, higher consequences for mistakes, or very little testable web functionality.
5. Shortlisted three software or platform programs: Tines (VDP), Hack The Box and Redis VDP.

## How to read a program (order used)

1. Safe harbor (is good-faith testing legally protected?)
2. Scope (which assets are listed, and is scope open or closed?)
3. Testing rules and prohibited actions
4. Exclusions and what counts as a valid finding
5. Track record (reports received, reports resolved, response and triage times)
6. Signal requirement (the minimum Signal a researcher needs before submitting)

## Program comparison

| | Tines (VDP) | Hack The Box | Redis VDP |
|---|---|---|---|
| Scope | Open scope, 2 assets, only tines.io has an application | Closed scope, 11 listed assets | 8 assets, 2 are source code or software |
| Signal needed | 0.0 | 1.0 | 1.0 |
| Reports in last 90 days | 11 | 19 | 232 |
| Main concern | Strict impact bar, slow triage | Manual testing only, one-account question, scope mismatch | Very crowded, mostly advanced targets |

## Key findings

- Tines: tines.com is a marketing site with no authentication, so only tines.io is useful. The program asks for real-world impact such as cross-tenant access.
- Hack The Box: the VDP Terms PDF lists 9 assets, but the HackerOne scope table lists 11. Automated scanning, crawling and fuzzing are prohibited, so all testing must be manual. The terms require accounts personally registered to the researcher and forbid simulating other users' accounts.
- Redis: the program is heavily reported (232 reports in 90 days against 20 resolved overall).
- Identity verification is not needed to submit to a VDP. It is needed to claim a @wearehackerone.com email alias. The account stays fully active without one.
- Tines accepts the X-HackerOne-Research header as an alternative to the alias.

## Action taken

Emailed security@hackthebox.com with three questions:

1. Are range.hackthebox.ai and profile.hackthebox.com in scope?
2. Is a second account of my own permitted for access control testing?
3. How should a new researcher with no Signal proceed?

## Decision status

No program has been chosen yet. The choice depends on the Hack The Box reply. Tines is the fallback because it has no minimum Signal requirement.

## Next session

- Check for a reply from Hack The Box.
- Decide on the first program.
- No testing until the scope and account rules are confirmed.
