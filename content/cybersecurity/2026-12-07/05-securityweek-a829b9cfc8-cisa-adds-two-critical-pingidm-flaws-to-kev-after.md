---
id: a829b9cfc8
title: CISA adds two critical PingIDM flaws to KEV after exploitation in attacks
original_title: Critical PingIDM Vulnerabilities Exploited in Attacks
url: https://www.securityweek.com/critical-pingidm-vulnerabilities-exploited-in-attacks/
source: SecurityWeek
kind: news
section: vulnerabilities
date: "2026-12-07"
published_at: "2026-12-07T10:49:47.000Z"
authors:
  - Ionut Arghire
comments: null
tags:
  - pingidm
  - ping-identity
  - cisa-kev
  - privilege-escalation
  - identity-management
  - exploited-vulnerability
  - news
why_read: >-
  The article gives the affected PingIDM versions, the fixed releases and the configuration update
  caveat, along with CISA's patch deadline and triage requirement.
rank: 5
interest_score: 7
depth_score: 5
novelty_score: 8
utility_score: 8
scored: true
model: claude-sonnet-5-5
---

CISA says attackers are exploiting two critical flaws in Ping Identity PingIDM, formerly ForgeRock Identity Management. CVE-2026-80325 lets authenticated attackers run arbitrary scripts on the IDM server through policy object validation. CVE-2026-80326 lets lower-privileged users bypass field-level access controls through managed object copying. Both score 9.3.

CVE-2026-80325 affects PingIDM 7.3.x through 8.1.x. New installations of 8.1.2, 8.0.3 and 7.5.4 are unaffected by default, but upgrading to those versions requires a configuration update. CVE-2026-80326 affects all releases since 7.0.0, according to the EUVD entry. Either flaw could lead to control of the application.

CISA added both to its KEV catalog days after public disclosure. Federal agencies have three days to patch under BOD 26-04 and must carry out forensic triage for prior compromise. Identity management servers hold broad access, so the triage step applies to anyone running affected versions, not only agencies.

No details of the exploitation have been published, so the scale and the attackers are unknown. The Ping Identity advisory sits behind a login.
