---
id: 7c3c353830
title: Emperador ransomware uses signed SystemKiller driver tool to disable security products
original_title: Emperador ransomware uses new SystemKiller tool to disable security
url: >-
  https://www.bleepingcomputer.com/news/security/emperador-ransomware-uses-new-systemkiller-tool-to-disable-security/
source: BleepingComputer
kind: news
section: threat-research
date: "2026-12-09"
published_at: "2026-12-09T11:00:00.000Z"
authors:
  - Bill Toulas
comments: null
tags:
  - ransomware
  - emperador
  - byovd
  - edr-evasion
  - symantec
  - rust
  - news
why_read: >-
  The original gives the SystemKiller mechanism, the vendor coverage, the encryptor's behaviour and
  a pointer to Symantec's published indicators of compromise.
rank: 8
interest_score: 7
depth_score: 6
novelty_score: 8
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

A newer ransomware group called Emperador is using a custom BYOVD tool, SystemKiller, to switch off security software before encrypting files. Symantec says it is a modified version of the open-source DefenderKiller. It uses a Microsoft-signed kernel driver, KSLDriver.sys, and has appeared in at least three attacks.

SystemKiller uses kernel access to terminate hardcoded security processes and stop them restarting. It repeats the termination every five seconds. It holds 1,210 hashed process names, of which researchers identified 138. These cover at least 30 vendors, including Microsoft, CrowdStrike, SentinelOne, Sophos, ESET, Kaspersky, McAfee, Trend Micro and Bitdefender.

In one incident the actor breached a financial services firm, then moved to a high-tech manufacturer in the same corporate group. A Rust-based encryptor was deployed at both. The group has been active since at least August and lists 63 victims on its leak site. Its encryptor uses ChaCha20, targets Windows and Linux, and wipes backups and shadow copies.

Defenders should note that a valid signature on a driver does not make it safe, and endpoint tools from many vendors can be killed from the kernel. Symantec saw signs of AI-assisted scripting, such as rapid revisions, but found no conclusive proof. It has published indicators of compromise.
