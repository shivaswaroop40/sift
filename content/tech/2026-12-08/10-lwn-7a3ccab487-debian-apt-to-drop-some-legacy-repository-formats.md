---
id: 7a3ccab487
title: Debian APT to drop some legacy repository formats from 2027 after critical flaw
original_title: "[$] Debian APT may obsolete some repository configurations in 2027"
url: https://lwn.net/Articles/1108845/
source: LWN
kind: news
section: security
date: "2026-12-08"
published_at: "2026-12-08T15:00:11.000Z"
authors:
  - jzb
comments: null
tags:
  - debian
  - apt
  - security
  - package-management
  - cve
  - news
why_read: >-
  The full LWN article should spell out which repository formats are affected and when, which the
  excerpt cuts off before saying.
rank: 10
interest_score: 6.7
depth_score: 6
novelty_score: 7
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

A critical flaw in Debian's APT, tracked as CVE-2026-109518, could have let an attacker get a malicious package installed, leading to remote code execution. It was patched quickly. The APT maintainer, Julian Andres Klode, has responded by starting to remove support for what he calls legacy repository formats.

Klode sent a notice to Debian's developer announcement list. It says that, beginning in 2027, some of APT's support for these formats will go. The source text is truncated at that point, so the exact formats and the timetable are not clear from what is available.
