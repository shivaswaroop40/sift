---
id: 5ec003ed50
title: Microsoft serves a single time server to most Windows devices, study finds
original_title: Microsoft Windows woefully behind the times at keeping time
url: >-
  https://www.theregister.com/offbeat/2026/12/31/microsoft-windows-woefully-behind-the-times-at-keeping-time/5313847
source: The Register
kind: news
section: papers
date: "2026-12-31"
published_at: "2026-12-31T11:33:00.000Z"
authors:
  - Joab Jackson
comments: null
tags:
  - ntp
  - microsoft
  - windows
  - timekeeping
  - network-time-security
  - news
why_read: >-
  It sets out the full comparison across Microsoft, Apple, Google, AWS, Cloudflare, Meta and Ubuntu,
  plus the w32tm commands for adding failover sources.
rank: 1
interest_score: 7.7
depth_score: 8
novelty_score: 8
utility_score: 7
scored: true
model: glm-5.3
---

A study in the Proceedings of the ACM on Networking measured how seven large providers keep time for their users. Eight European researchers used the RIPE Atlas network, polling from over 15,000 vantage points across 183 countries, with roughly 9,000 probes aimed at Microsoft. More than half of those requests returned a single IP address for time.windows.com. Three Microsoft servers in Europe drifted up to 50 milliseconds out of sync for several hours, and affected Windows devices had no way to detect or reject the bad timestamps.

Single-sourcing removes failover and cross-checking, and RFC 8633 recommends at least four time sources per client. The stakes are real. In July, Telstra suffered a 12-hour mobile outage, including emergency calls, after one internal NTP server set its clock back to 2006 and the change propagated downstream, causing servers to reject certificates. Precision workloads are exposed too. European algorithmic trading requires accuracy within 100 microseconds and 5G needs 1.5 microseconds, far tighter than the roughly 21 milliseconds most providers achieve.

Microsoft also lags on protocol. It is the only provider surveyed still running NTP version 3, which debuted in 1992, and it has no IPv6 support for time. AWS dedicates 90 IPv4 addresses to timekeeping and Apple provides 53; Microsoft has 12 serving its 1.4 billion devices, none in the Southern Hemisphere. Only Cloudflare and Ubuntu support Network Time Security, and only Cloudflare signs its time service with DNSSEC. Engineers have questioned the key management overhead NTS adds at scale.

Admins have partial remedies. Windows offers the NIST server as a second choice and w32tm accepts multiple time servers, though this gives failover rather than accuracy, since no cross-checking happens. Windows supports PTP, but not through the public time.windows.com service. The researchers describe the problems they found as easy to fix.
