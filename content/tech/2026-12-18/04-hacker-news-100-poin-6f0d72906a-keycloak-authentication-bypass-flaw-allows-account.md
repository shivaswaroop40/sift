---
id: 6f0d72906a
title: Keycloak authentication bypass flaw allows account takeover
original_title: Keycloak authentication bypass/account takeover vulnerability
url: https://nvd.nist.gov/vuln/detail/cve-2026-127227
source: Hacker News (100+ points)
kind: community
section: security
date: "2026-12-18"
published_at: "2026-12-17T20:44:55.000Z"
authors:
  - mahmoudimus
comments: https://news.ycombinator.com/item?id=50942394
tags:
  - keycloak
  - security
  - cve
  - authentication
  - identity
  - community
why_read: The NVD entry and CERT Europa advisory carry the affected versions and fix details the post omits.
rank: 4
interest_score: 7.3
depth_score: 5
novelty_score: 8
utility_score: 9
scored: true
model: glm-5.3
---

NVD has published CVE-2026-127227, a vulnerability in Keycloak that permits authentication bypass and account takeover. CERT Europa has issued a security advisory covering the same flaw. The Hacker News thread drew 383 points and 113 comments. The submission links the NVD record and the CERT Europa advisory as its two sources.

Keycloak is an identity and access management server. Applications delegate their sign-in to it, so an authentication bypass there can expose every service that trusts it rather than a single app. Account takeover raises the stakes further, because a stolen session inherits the victim's permissions across all of those services at once.

The submission itself is thin. It names the CVE and points to the NVD entry and the CERT Europa advisory, but it states no affected versions, severity score, or patch status. Treat the NVD record and the advisory as the primary sources before planning an upgrade.
