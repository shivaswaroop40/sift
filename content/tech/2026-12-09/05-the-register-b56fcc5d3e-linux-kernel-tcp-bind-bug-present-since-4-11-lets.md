---
id: b56fcc5d3e
title: Linux kernel TCP bind bug present since 4.11 lets local attacker hijack listening ports
original_title: Nine-year-old Linux kernel bug could let attackers snoop, hijack network traffic
url: >-
  https://www.theregister.com/security/2026/12/08/nine-year-old-linux-kernel-bug-could-let-attackers-snoop-hijack-network-traffic/5315371
source: The Register
kind: news
section: security
date: "2026-12-09"
published_at: "2026-12-08T18:46:00.000Z"
authors:
  - Brandon Vigliarolo
comments: null
tags:
  - linux-kernel
  - tcp
  - cve
  - security
  - patching
  - news
why_read: >-
  The article gives the exact exploit conditions and fixed stable versions, so you can judge whether
  your multi-tenant or untrusted-code hosts need an urgent kernel update.
rank: 5
interest_score: 7
depth_score: 6
novelty_score: 7
utility_score: 8
scored: true
model: claude-sonnet-5-5
---

A flaw in the Linux kernel's TCP implementation, tracked as CVE-2026-143532 with a CVSS score of 7.8, has existed since kernel 4.11 in April 2017. Juan Agustin Niccolini found and fixed it. The kernel caches one socket that has already passed the port-binding conflict check. A port reuse request resembling that cached socket is accepted without a further check.

The attacker then listens on the victim's address and port. They can read all TCP traffic sent to that port and take it over, without disrupting the legitimate listener. Niccolini's oss-security post includes a full proof of concept. He says there is no evidence of exploitation in the wild.

Exploitation needs several conditions. The target must listen on 0.0.0.0, the IPv4 wildcard. It must not also listen on IPv6 on the same port. The attacker must have permission to bind to that port. This is a local, unprivileged attack, not a remote one.

Niccolini says there is no general mitigation without side effects. Restricting unprivileged port binding can block the attack but may break legitimate services. Versions 4.11 to 7.4-rc3 are affected. Fixes are in 7.4-rc4 and stable releases 6.1.194, 6.6.164, 6.12.121, 6.18.67 and 7.3.8.
