---
id: "9674159760"
title: HPE patches 21 Networking COP flaws, including two hardcoded credential bugs
original_title: HPE warns of hardcoded credentials in Networking COP platform
url: >-
  https://www.bleepingcomputer.com/news/security/hpe-warns-admins-of-networking-cop-hardcoded-credentials/
source: BleepingComputer
kind: news
section: vulnerabilities
date: "2026-12-03"
published_at: "2026-12-02T11:31:04.000Z"
authors:
  - Sergiu Gatlan
comments: null
tags:
  - hpe
  - networking-cop
  - hardcoded-credentials
  - cve-2026-137285
  - cve-2026-137286
  - patching
  - news
why_read: >-
  The article gives the CVE identifiers and HPE's interim network-restriction advice for teams
  running COP who cannot patch immediately.
rank: 9
interest_score: 6.7
depth_score: 6
novelty_score: 6
utility_score: 8
scored: true
model: claude-sonnet-5-5
---

HPE has released updates for 21 vulnerabilities in its Networking Central On-Premises (COP) management platform. Two are maximum-severity hardcoded credential flaws, CVE-2026-137285 and CVE-2026-137286. An unauthenticated remote attacker could use them to gain admin control through SSH login, or to read sensitive information. HPE says both are low-complexity and need no user interaction.

HPE also fixed critical bugs CVE-2026-137288, which allows command injection by low-privileged users, and CVE-2026-137287, which gives administrative access. COP is aimed at air-gapped, regulated and data-sovereignty environments. A compromise there exposes the management plane of networks that were built to be isolated.

HPE reports no public discussion or exploit code and no known exploitation in the wild. It still urges customers to patch quickly. As mitigation, it advises restricting the CLI and web management interfaces to a dedicated layer 2 segment or VLAN, or controlling them with firewall policies at layer 3 and above, plus accounting controls for logging user activity.
