---
id: ec1f21e907
title: DNSSEC validation flaw let BIND, Knot and PowerDNS authenticate forged answers
original_title: DNSSEC Flaw Let Attackers Trick Major DNS Resolvers Into Authenticating Forged Answers
url: https://thehackernews.com/2026/12/dnssec-flaw-let-attackers-trick-major.html
source: The Hacker News
kind: news
section: vulnerabilities
date: "2026-12-24"
published_at: "2026-12-23T12:56:04.000Z"
authors:
  - info@thehackernews.com (The Hacker News)
  - info@thehackernews.com (The Hacker News)
comments: null
tags:
  - dnssec
  - dns
  - bind
  - knot-resolver
  - powerdns
  - vulnerability
  - news
why_read: >-
  The original gives the attack mechanism, affected versions and patch status, which the truncated
  excerpt does not include.
rank: 3
interest_score: 7.3
depth_score: 7
novelty_score: 8
utility_score: 7
scored: true
model: glm-5.3
---

A flaw in DNSSEC validation allowed three widely used DNS resolvers, BIND, Knot Resolver, and PowerDNS Recursor, to return forged addresses for nonexistent names and mark the answers as authenticated. An attacker needed only a DNSSEC-signed domain of their own. That was enough to make a vulnerable resolver serve forged answers for nonexistent names in the parent zone above it. No intercepted traffic was required.

DNSSEC is the mechanism that lets resolvers verify answers cryptographically. When a resolver marks forged data as authenticated, clients that trust that flag lose their main defence against DNS spoofing. Anyone running one of these three resolvers in production should check for patches and treat the affected versions as a priority.

The source text is truncated mid-sentence. It omits the vulnerability identifier, the disclosure timeline, and the patched versions for each resolver. It also cuts off before stating the second condition the attack avoids, beyond intercepted traffic. Read the original for those details before planning a patch cycle.
