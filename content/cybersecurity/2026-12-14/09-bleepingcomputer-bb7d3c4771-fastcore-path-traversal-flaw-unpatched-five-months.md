---
id: bb7d3c4771
title: Fastcore path traversal flaw unpatched five months after disclosure
original_title: Critical Python fastcore flaw unpatched 5 months after disclosure
url: >-
  https://www.bleepingcomputer.com/news/security/critical-python-fastcore-flaw-unpatched-5-months-after-disclosure/
source: BleepingComputer
kind: news
section: vulnerabilities
date: "2026-12-14"
published_at: "2026-12-14T19:32:22.000Z"
authors:
  - Bill Toulas
comments: null
tags:
  - fastcore
  - python
  - path-traversal
  - tar-extraction
  - cve
  - dependency
  - news
why_read: >-
  The original gives the PoC exploit conditions, the affected dependency list, and interim
  mitigations while no patch exists.
rank: 9
interest_score: 6.7
depth_score: 6
novelty_score: 7
utility_score: 7
scored: true
model: glm-5.3
---

A critical path traversal flaw in the Python library fastcore remains unpatched more than five months after responsible disclosure. CVE-2026-65320 affects the archive extraction utility in the fastcore.xtras module, letting a crafted TAR archive write files outside the intended extraction directory. Researcher Rahul Karne reported it privately to VulnCheck on July 20 and released exploit code on September 26. The latest release, version 2.3.20, is still vulnerable.

Fastcore has more than 19 million monthly downloads and supports Google Colab, Kaggle, fast.ai, FastDownload, and packages such as ghapi. Exploitation enables arbitrary file writes, tampering with configuration and executables, and code execution, echoing the 2018 Zip-Slip bug. NVD lists the affected range as ending at 2.2.44, so vulnerability scanners may not flag newer releases, giving a false sense of safety.

No attacks have been confirmed, but Karne warns that detection is difficult because fastcore runs as an underlying dependency in other applications. As a stopgap, he suggests upgrading to Python 3.14 or later, which defaults to a stricter TAR extraction policy, and avoiding extraction of untrusted TAR archives with fastcore. More than 30 commits have touched the affected file since his report without fixing the vulnerable functions.
