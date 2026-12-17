---
id: 862fb1b5cf
title: PgBouncer 1.26.2 fixes 10 CVEs including login with the password 'md5'
original_title: PgBouncer 1.26.2 fixes 10 CVEs, including login with the password 'MD5'
url: https://www.pgbouncer.org/changelog.html#pgbouncer-126x
source: Hacker News (100+ points)
kind: community
section: security
date: "2026-12-17"
published_at: "2026-12-17T01:12:08.000Z"
authors:
  - wondersky
comments: https://news.ycombinator.com/item?id=50928992
tags:
  - pgbouncer
  - postgresql
  - security
  - cve
  - authentication
  - connection-pooling
  - community
why_read: >-
  The changelog gives the exact versions, configuration preconditions and auth methods affected by
  each of the ten CVEs.
rank: 6
interest_score: 7
depth_score: 6
novelty_score: 7
utility_score: 8
scored: true
model: glm-5.3
---

PgBouncer 1.26.2, released 2026-12-15, fixes ten CVEs. The oldest, CVE-2026-145678, affects versions 1.6.0 through 1.26.1. When auth_query returned a NULL password, PgBouncer stored the string md5 as that user's password and then accepted md5 as a valid password. With the default auth_query this hits roles whose password has expired and roles with no password. Anyone knowing such a role name could log in unauthenticated, under plain, md5 and scram-sha-256 auth.

The release also patches cross-user SQL execution. In transaction and statement pooling, PgBouncer could return a server connection to the pool while its client was still forwarding a packet, for example a large CopyData message. The remainder went to whichever connection next reused the slot, including one authenticated as a different user in another database. A client with a single valid login could execute SQL as that user. The default session pooling mode is not affected.

Other fixes close an auth_query race that let a client finish logging in while still attached to the auth_user connection, so its queries ran with auth_user privileges under plain, trust, cert and peer auth. The earlier fix for CVE-2026-6665 was incomplete, and a malicious backend sending a long SCRAM nonce could still overflow the stack by up to 45 bytes. Some bugs need non-default settings, such as prepared statements enabled, max_packet_size raised, or hba auth with ldap rules.

The md5 bug has existed since 1.6.0, so deployments that skipped recent upgrades are exposed too. The release also fixes a crash when a database is killed while one of its clients is still logging in, and fixes the build with OpenSSL 4.0.
