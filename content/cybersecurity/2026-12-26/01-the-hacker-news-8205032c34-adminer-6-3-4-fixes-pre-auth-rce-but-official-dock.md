---
id: 8205032c34
title: Adminer 6.3.4 fixes pre-auth RCE, but official Docker image still vulnerable
original_title: Adminer Fixes Critical Pre-Auth RCE Flaw, But Official Docker Image Still Ships Vulnerable Version
url: https://thehackernews.com/2026/12/adminer-fixes-critical-pre-auth-rce.html
source: The Hacker News
kind: news
section: vulnerabilities
date: "2026-12-26"
published_at: "2026-12-25T15:53:47.000Z"
authors:
  - info@thehackernews.com (The Hacker News)
  - info@thehackernews.com (The Hacker News)
comments: null
tags:
  - adminer
  - rce
  - docker
  - postgresql
  - patching
  - news
why_read: >-
  You get the fixed version, the attack path via the PostgreSQL connection code, the 9.8 rating, and
  the warning that the official Docker image still ships the vulnerable build.
rank: 1
interest_score: 8
depth_score: 7
novelty_score: 9
utility_score: 8
scored: true
model: glm-5.3
---

Adminer has released version 6.3.4 to close a critical remote code execution flaw. A visitor without an account could run code on the web server through the login page, via the tool's PostgreSQL connection code. The maintainer rates the flaw 9.8 out of 10 in a security advisory. The official Docker image is affected as it ships, because it still contains the vulnerable version.

The flaw is reachable before authentication, so any exposed Adminer instance can be attacked without credentials. Patching the application alone is not enough if you deploy the official Docker image, which still ships the vulnerable build. Check which version your containers actually run, move to 6.3.4, and treat container images as a separate patch surface from the package itself.

The source text is truncated mid-sentence, so details on workarounds, the disclosure timeline, and any signs of active exploitation are not available from this report. Treat the maintainer's advisory as the authoritative source for patching steps. What the available text does establish is the attack path, the 9.8 severity rating, and the gap between the fixed release and the Docker image.
