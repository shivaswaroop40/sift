---
id: 5cd4e5c904
title: Linux TCP socket-reuse shortcut let any local user steal another's port since 2017
original_title: Unprivileged users can hijack TCP ports on Linux kernels since 4.11
url: https://www.openwall.com/lists/oss-security/2026/12/07/3
source: Hacker News (100+ points)
kind: community
section: security
date: "2026-12-08"
published_at: "2026-12-07T21:06:26.000Z"
authors:
  - acossta
comments: https://news.ycombinator.com/item?id=50800677
tags:
  - linux-kernel
  - cve
  - tcp
  - security
  - so-reuseport
  - privilege-escalation
  - community
why_read: >-
  Read the advisory for the exact kernel mechanism and the working proof-of-concept script that
  hijacks a running TCP service.
rank: 1
interest_score: 8.3
depth_score: 8
novelty_score: 9
utility_score: 8
scored: true
model: claude-sonnet-5
---

CVE-2026-143532 affects every Linux kernel from v4.11 (2017) to v7.4-rc3. A performance optimisation lets a later SO_REUSEPORT socket skip the usual conflict check if it resembles a cached socket, but the shortcut ignores SO_BINDTODEVICE and IPV6_V6ONLY. An unprivileged attacker binds an IPv6-only seed socket, then a dual-stack socket that the kernel wrongly treats as non-conflicting, hijacking a victim's TCP service on 0.0.0.0 without stopping or restarting it.

No privileges or special configuration are needed, and the working proof of concept takes over a service like MySQL on port 3306 and prints client traffic. Any multi-tenant host, container setup, or shared server running TCP services bound to 0.0.0.0 is exposed, which covers a huge fraction of real-world Linux deployments.

Fixes landed in 6.1.194, 6.6.164, 6.12.121, 6.18.67 and 7.3.8. There is no clean mitigation short of patching; restricting unprivileged port binding can help but needs per-system tuning and may break existing services. CVSS is rated 7.8 high.
