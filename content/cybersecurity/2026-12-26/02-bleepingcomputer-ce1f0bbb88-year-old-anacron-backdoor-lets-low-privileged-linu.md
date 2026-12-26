---
id: ce1f0bbb88
title: Year-old Anacron backdoor lets low-privileged Linux users gain root
original_title: Google finds year-old Anacron backdoor affecting Debian, Ubuntu, Kali Linux
url: >-
  https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/
source: BleepingComputer
kind: news
section: cloud-and-supply-chain
date: "2026-12-26"
published_at: "2026-12-25T15:21:32.000Z"
authors:
  - Lawrence Abrams
comments: null
tags:
  - anacron
  - debian
  - backdoor
  - privilege-escalation
  - supply-chain
  - linux
  - news
why_read: >-
  You will get the trigger mechanism, affected versions, and the /tmp file pattern needed to detect
  this backdoor.
rank: 2
interest_score: 8
depth_score: 7
novelty_score: 9
utility_score: 8
scored: true
model: glm-5.3
---

Google security researcher Charlie Schaezlein has found a backdoor in Debian's Anacron packages, introduced on 18 December 2025 through a commit by a person named Henri P that claimed to fix a bug. Tracked as CVE-2026-159651, it affects versions 2.3-46 through 2.3-53, which shipped in Debian's unstable, testing and experimental branches, and reached Ubuntu 26.10 and Kali Linux. Debian 13 stable ships 2.3-43 and is unaffected. Debian removed the code in 2.3-53.1 on 24 December.

The malicious code is spread across functions that parse configuration files, verify file hashes, execute scheduled jobs and send email notifications. It watches for a 4KB file at /tmp/anacron-XXXXXXX, with the suffix generated from system time. It then decodes a Base64 string hidden in an error message to obtain the expected payload SHA256, checks the file's hash, and if it matches executes the file's contents as a root command through Anacron's email notification feature. Because /tmp is writable by unprivileged users, an attacker with a foothold could reach root.

Google has not recovered the original payload, which it suspects is a stager for further code. It confirmed the mechanism by modifying a vulnerable binary to accept a test payload, then ran a command with root privileges without any scheduled tasks configured. It is unclear whether the backdoor was ever used in attacks or whether other downstream distributions shipped the affected packages. Operators running versions 2.3-46 to 2.3-53 should upgrade and check for signs of compromise.
