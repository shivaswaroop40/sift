---
id: c5813b9856
title: Two MariaDB bugs chain into post-auth RCE for any user able to log in
original_title: MariaDB Post-Auth RCE
url: https://brosu.dev/posts/mariadb-postauth-rce/
source: Lobsters
kind: community
section: security
date: "2026-12-17"
published_at: "2026-12-16T23:22:38.000Z"
authors:
  - brosu.dev via Helithumper
  - brosu.dev via Helithumper
comments: https://lobste.rs/s/j1j1k4/mariadb_post_auth_rce
tags:
  - mariadb
  - security
  - rce
  - stack-overflow
  - info-leak
  - sql
  - community
why_read: >-
  The writeup walks through the RPAD overflow, the DECODE_HISTOGRAM stack leak, and the full ROP
  chain, with exploit SQL and version ranges.
rank: 4
interest_score: 7.3
depth_score: 6
novelty_score: 8
utility_score: 8
scored: true
model: glm-5.3
---

Two security advisories for MariaDB carry CVSS scores of 9.9 and 4.3. Chained, they give full post-auth remote code execution on any MariaDB server. Any account that can authenticate is enough; no grants on any tables are needed. The researcher reported a working proof of concept on 9 October, and the first fixed release, 13.2.1, landed on 17 November. CVE identifiers are still pending.

The practical impact is that a database login with no privileges is now a foothold on the host. Any multi-tenant service that hands out MariaDB accounts, or any exposed instance with weak credentials, gives an attacker code execution. The 9.9 bug has been in the codebase since 2003. Affected versions include 10.11.1 to 10.11.19, 11.4.1 to 11.4.13, 11.8.1 to 11.8.9, 12.3.1 to 12.3.3, and 13.0.1 to 13.1.1.

The overflow sits in RPAD, in sql/item_strfunc.cc. The function sizes its buffer from character-set metadata taken at statement preparation, but a WHERE clause can swap the pad string to ucs2 at evaluation time. Padding a one-byte latin1 character with 765 two-byte ucs2 characters against a 766-byte buffer smashes the stack by 765 bytes. LPAD and INSERT show the same pattern.

The second bug is an info leak in DECODE_HISTOGRAM. For JSON_HB histograms the function returns a pointer into a stack buffer, so a SELECT can read whatever the stack holds. The author uses it to leak the stack canary and an ASLR base, then builds a ROP chain that calls posix_spawnp to run commands, with a waitpid call so the server does not crash after each one.
