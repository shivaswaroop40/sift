---
id: cbd18d9156
title: Naive version checks produced false positives in Windows vulnerability detection
original_title: "Detecting OS vulnerabilities: the problems we faced and how we solved them in Kaspersky VM"
url: https://securelist.com/operation-system-vulnerability-management/122477/
source: Securelist
kind: research
section: defence
date: "2026-12-24"
published_at: "2026-12-24T08:00:08.000Z"
authors:
  - Igor Andreev
  - Ilya Denisenko
comments: https://securelist.com/operation-system-vulnerability-management/122477/#respond
tags:
  - vulnerability-management
  - windows
  - patching
  - false-positives
  - msrc
  - kb-supersession
  - research
why_read: >-
  You get the full detection design, including the Linux half, where vendor OVAL data brought its
  own problems on Debian and RPM systems.
rank: 5
interest_score: 6.7
depth_score: 8
novelty_score: 6
utility_score: 6
scored: true
model: glm-5.3
---

Kaspersky has described the engineering behind OS vulnerability detection in its Vulnerability Management product. The obvious approach, parsing vendor advisories and comparing versions, produced a suspiciously huge number of findings, many of them false positives. Windows keeps no single record of installed updates, so the team pulled KB data from the registry, WMI, the Windows Update API, event logs and ETL files. Even combined, these sources could not guarantee full coverage, though the merged result was good enough for real-world detection.

For teams running or building patch detection, the lesson is that version comparison alone is unsound. Cumulative updates mean a host missing the advisory's KB may already carry the fix in a newer one, so detection must map the full supersession chain. Kaspersky used the Microsoft Update Catalog for this and still found gaps, such as KB5121576 having no description page. Where incomplete host inventory meets an incomplete chain, the resulting false positive needs manual analysis, and even accurate advisory data cannot compensate for an imprecise inventory.

MSRC data caused further problems. Advisories sometimes omit the fixed version, list the wrong one, or misspell product names, so the team consults support.microsoft.com and GitHub. Marketing labels such as Windows 11 22H2 and 23H2 require knowing the earliest vulnerable version, which advisories did not always include, so Kaspersky built its own version reference database. Some fixes also need extra steps. Remediating CVE-2025-21204 requires creating an inetpub folder with correct permissions, and an LLM was used to flag such mandatory steps before checks were hand-built.
