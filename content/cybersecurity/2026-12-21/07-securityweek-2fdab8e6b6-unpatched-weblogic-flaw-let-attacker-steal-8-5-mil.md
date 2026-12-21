---
id: 2fdab8e6b6
title: Unpatched WebLogic flaw let attacker steal 8.5 million HMRC contact records
original_title: British Tax Agency Data Breach Impacts 8.5 Million
url: https://www.securityweek.com/british-tax-agency-data-breach-impacts-8-5-million/
source: SecurityWeek
kind: news
section: incidents
date: "2026-12-21"
published_at: "2026-12-21T10:40:10.000Z"
authors:
  - Ionut Arghire
comments: null
tags:
  - hmrc
  - data-breach
  - weblogic
  - patch-management
  - cve-2017-10271
  - uk-gdpr
  - news
why_read: >-
  The ICO reprimand details how a six-year-old WebLogic flaw, deferred patching and absent
  monitoring let an attacker exfiltrate 8.5 million records unnoticed.
rank: 7
interest_score: 6
depth_score: 6
novelty_score: 7
utility_score: 5
scored: true
model: glm-5.3
---

Britain's tax agency HMRC has confirmed that an attacker stole the contact details of 8.5 million people in 2023. The Information Commissioner's Office issued a reprimand after finding the attacker exploited CVE-2017-10271, a WebLogic flaw patched in 2017, on September 1, 2023. HMRC had known about the vulnerable system since March 2023 but deferred patching until a planned data centre migration due in December 2023.

The ICO found HMRC had not scanned the vulnerable system or run penetration tests before the attack. The attacker stayed undetected until October 25, 2023, running scripts to download personal data multiple times. HMRC only found evidence of exfiltration on January 30, 2024, after the NCSC warned of a possible attack, and confirmed the theft on February 5. Deferring a patch for a migration deadline extended the exposure window by six months.

The stolen records were mostly names, addresses and contact times, though at least one included a National Insurance number. HMRC never notified the affected individuals, arguing the value of notification would be negligible, and the ICO agreed notification was not required under UK GDPR. The attacker also attempted lateral movement through Oracle Coherence CVE-2020-2555 but failed. HMRC says no tax accounts were accessed and it found no evidence of fraud or financial loss.
