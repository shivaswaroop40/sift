---
id: 73bbaa3d71
title: 24-year-old Oracle XML DB flaw allows unauthenticated command execution
original_title: 24-year-old Oracle24Shell database flaw lets remote hackers run commands
url: >-
  https://www.bleepingcomputer.com/news/security/24-year-old-oracle24shell-database-flaw-lets-remote-hackers-run-commands/
source: BleepingComputer
kind: news
section: vulnerabilities
date: "2026-12-17"
published_at: "2026-12-16T18:15:05.000Z"
authors:
  - Bill Toulas
comments: null
tags:
  - oracle
  - rce
  - cve-2026-127507
  - xml-db
  - database-security
  - patching
  - news
why_read: >-
  The Xint analysis explains the integer underflow mechanism and the exact conditions needed to
  exploit Oracle XML DB without credentials.
rank: 3
interest_score: 8
depth_score: 7
novelty_score: 9
utility_score: 8
scored: true
model: glm-5.3
---

Oracle has fixed CVE-2026-127507, a pre-authentication remote code execution flaw in Oracle XML DB that has existed since Oracle Database 9.2.0.1 shipped in 2002. The bug, dubbed Oracle24Shell and scored 9.8, is an integer underflow triggered by malformed HTTP Authorization headers, causing an out-of-bounds memory write. Xint researcher Taisic Yun demonstrated arbitrary operating system command execution as the oracle account on the latest Oracle Database Free for Linux, without database credentials.

The vulnerable XDB component is reachable in default configurations over TCP ports 8080 or 1521, and Oracle describes the flaw as easily exploitable. The oracle account has no root privileges, but it can read and modify database files, access configuration files, disrupt database operations, and run OS commands. An attacker must know the target's XDB service name, though Oracle Database Free uses a predictable default.

Previdian notes that no working proof-of-concept is in circulation and that the demonstration covered only one release branch, albeit the latest. Oracle advises upgrading to 19.33 or 23.26.4 or later, or applying the December 2026 update for the 21.x branch. Where immediate patching is not possible, restrict TCP port 1521 to trusted clients and disable or block unused XDB HTTP access.
