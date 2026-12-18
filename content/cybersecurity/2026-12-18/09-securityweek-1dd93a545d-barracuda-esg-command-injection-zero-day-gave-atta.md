---
id: 1dd93a545d
title: Barracuda ESG command injection zero-day gave attackers root access
original_title: Barracuda Warns of Third Exploited ESG Vulnerability Since November
url: https://www.securityweek.com/barracuda-warns-of-third-exploited-esg-vulnerability-since-november/
source: SecurityWeek
kind: news
section: vulnerabilities
date: "2026-12-18"
published_at: "2026-12-18T09:12:30.000Z"
authors:
  - Eduard Kovacs
comments: null
tags:
  - barracuda
  - zero-day
  - command-injection
  - email-security
  - cisa-kev
  - news
why_read: >-
  You get the exploitation timeline, the firmware upgrade requirement, and CISA's forensic triage
  mandate for affected appliances.
rank: 9
interest_score: 7
depth_score: 6
novelty_score: 7
utility_score: 8
scored: true
model: glm-5.3
---

Barracuda has disclosed CVE-2026-151754, a critical command injection flaw in its Email Security Gateway (ESG) appliances, scored 9.2 and exploitable remotely without authentication. The bug sits in how the ESG web interface processes email metadata stored in logs, and requires network access to that interface. Attackers exploited it as a zero-day, gaining root privileges on a limited number of appliances, deleting log entries and planting files to maintain access.

This is the third exploited ESG vulnerability since November, after CVE-2026-116606 and CVE-2026-111560, and the patches for those earlier flaws do not address this one. Barracuda warns that installing the patch does not reverse attacker modifications, so breached appliances need forensic review rather than a simple update. CISA has added the CVE to its KEV catalog with a December 20 deadline for federal agencies and a requirement for forensic triage.

Appliances configured for automatic security updates have already received the fix, but firmware versions 9.1.x and older must be upgraded first. Censys identified roughly 3,400 ESG appliances with internet-accessible mail services, most in the United States, followed by China and Germany. The number actually vulnerable is unknown. Barracuda has not said when attacks began, who is behind them, or whether any data was stolen.
