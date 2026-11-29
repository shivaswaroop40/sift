---
id: 58ec4f8159
title: Q-Dir and DesktopOK installers on official site trojanised with Python RAT
original_title: Q-Dir and DesktopOK Windows utilities compromised to push Python RAT
url: >-
  https://www.bleepingcomputer.com/news/security/q-dir-and-desktopok-windows-utilities-compromised-to-push-python-rat/
source: BleepingComputer
kind: news
section: cloud-and-supply-chain
date: "2026-11-29"
published_at: "2026-11-28T15:32:49.000Z"
authors:
  - Bill Toulas
comments: null
tags:
  - supply-chain
  - rat
  - python
  - windows
  - q-dir
  - desktopok
  - news
why_read: >-
  The original has the affected version numbers, the hash-checking advice and the persistence and
  RAT capabilities to use when hunting for this on admin and power-user machines.
rank: 1
interest_score: 7
depth_score: 5
novelty_score: 8
utility_score: 8
scored: true
model: claude-sonnet-5-5
---

AhnLab's ASEC found that installers for the Windows tools Q-Dir and DesktopOK, distributed through the developer's SoftwareOK website, were tampered with to deliver a Python-based remote access trojan. The malicious builds are signed with a certificate issued to the legitimate developer, Nenad Hrg. Both fresh downloads and updates of existing installs were affected.

Affected versions are Q-Dir 12.83.0.0, 12.84.0.0 and 12.85.0.0, and DesktopOK 12.82.0.0 and 12.85.0.0. Not every build in those ranges was infected. ASEC published SHA-256 hashes to tell clean installers from bad ones. Users who recently installed or updated should treat the host as potentially compromised.

The RAT creates a scheduled task for persistence. It can run shell commands and Python code, transfer files and take screenshots. It also reports system details to the C2 server, including which security products are running, checked against a list of 1,206 AV and EDR process names.

ASEC could not establish how the installers were replaced or when they were distributed. It warns that removing the trojanised tool does not remove the RAT. The developer had not responded to BleepingComputer at publication.
