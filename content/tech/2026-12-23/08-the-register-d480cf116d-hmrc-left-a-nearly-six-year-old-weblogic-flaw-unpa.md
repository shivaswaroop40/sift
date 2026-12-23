---
id: d480cf116d
title: HMRC left a nearly six-year-old WebLogic flaw unpatched and attackers stole 8.5M records
original_title: UK tax collector gambled on delaying 6-year-old patch – and lost 8.5M customer records
url: >-
  https://www.theregister.com/public-sector/2026/12/22/uk-tax-collector-gambled-on-delaying-6-year-old-patch-and-lost-85m-customer-records/5317960
source: The Register
kind: news
section: security
date: "2026-12-23"
published_at: "2026-12-22T12:32:00.000Z"
authors:
  - Carly Page
comments: null
tags:
  - hmrc
  - patching
  - data-breach
  - oracle
  - public-sector
  - news
why_read: >-
  The original sets out HMRC's risk-acceptance rationale, the missed patch deadlines, and the ICO's
  reasoning for issuing a reprimand rather than a fine.
rank: 8
interest_score: 6.3
depth_score: 6
novelty_score: 7
utility_score: 6
scored: true
model: glm-5.3
---

The ICO has reprimanded HM Revenue and Customs over a 2023 intrusion in which an attacker stole call centre contact data on 8,500,001 people. HMRC had known since March 2023, when a third party alerted it, that a legacy datacentre server carried CVE-2017-10271, an Oracle WebLogic flaw with a patch available since October 2017. It judged the risk acceptable given a datacentre exit planned for December 2023. The migration slipped, and the attacker broke in on September 1.

The reasoning is common in legacy estates. HMRC said patching required a high degree of planning and risked disrupting critical customer-facing applications, so it waited for the migration. Its own patch policy, dated January 2023, required high-risk flaws to be fixed within 30 days, and the government's Cyber Essentials scheme allows 14. The attacker also tried CVE-2020-2555, a critical Oracle flaw fixed since January 2020, to move laterally. That attempt failed, but HMRC had neither scanned the systems nor penetration tested them.

Detection lagged by months. The attacker siphoned data on multiple occasions in October 2023, taking names, addresses and the dates and times of contact, plus one person's date of birth, sex, phone numbers and National Insurance number. HMRC only began investigating after the National Cyber Security Centre alerted it on January 19, 2024, nearly three months after the last recorded attacker activity. The two flaws were patched on February 9, 2024, with the work finished on December 13.

The ICO found HMRC in breach of data protection law since May 2018 but issued no fine, citing the low sensitivity of most of the data, no evidence of harm, and the department's technical debt. None of the 8.5 million people affected were notified. The ICO agreed the incident did not warrant notification under UK GDPR. HMRC says no tax accounts were accessed and no fraud has been linked. It expects to close its remaining legacy datacentres by the end of 2028.
