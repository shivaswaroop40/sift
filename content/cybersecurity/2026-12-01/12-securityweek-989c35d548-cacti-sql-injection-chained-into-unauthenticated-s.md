---
id: 989c35d548
title: Cacti SQL injection chained into unauthenticated shell exploited a day after PoC
original_title: ‘4HTTP2SHELL’ Cacti Vulnerability Exploited in Attacks
url: https://www.securityweek.com/4http2shell-cacti-vulnerability-exploited-in-attacks/
source: SecurityWeek
kind: news
section: vulnerabilities
date: "2026-12-01"
published_at: "2026-11-30T18:38:45.000Z"
authors:
  - Ionut Arghire
comments: null
tags:
  - cacti
  - sql-injection
  - exploitation
  - poc
  - network-monitoring
  - rce
  - news
why_read: >-
  The article gives the four-step exploit mechanism, the timeline from PoC to in-the-wild attacks,
  and the short list of mitigations while 1.2.32 is awaited.
rank: 12
interest_score: 6.7
depth_score: 5
novelty_score: 7
utility_score: 8
scored: true
model: claude-sonnet-5-5
---

Attackers began exploiting a Cacti SQL injection flaw on 27 November, one day after proof-of-concept code was published. The bug affects Cacti Core 1.2.31, scores 8.8 on CVSS and has no CVE yet. Previdian observed nearly 1,800 attempts. Maintainers have patched the 1.2.x and develop branches, with fixes due in 1.2.32.

The flaw lets a user with default 'Normal User' permissions read and write the whole Cacti database, which leads to administrator takeover and command execution. The published exploit, 4HTTP2SHELL, chains it with guest access and real-time graph handling. Four HTTP requests turn it into a shell without an account or valid session.

The attack path is quiet. A guest session, a profile update, a preview and a graph request are all normal traffic, with no upload, shell-like URL or authentication event. An unvalidated display setting reaches a query that runs multiple statements. One statement sets a poller command, which a guest-reachable page then executes.

Cacti has disabled the guest account by default since version 0.8.7, so exposure depends on it having been enabled. The advice is to disable guest access, restrict Cacti to trusted networks, review unexpected changes to user settings and enforce least privilege.
