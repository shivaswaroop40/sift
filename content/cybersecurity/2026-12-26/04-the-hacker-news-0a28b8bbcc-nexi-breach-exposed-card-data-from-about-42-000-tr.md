---
id: 0a28b8bbcc
title: Nexi breach exposed card data from about 42,000 transactions, including some CVVs
original_title: Nexi Breach Exposes Card Data From About 42,000 Transactions, Including Some CVVs
url: https://thehackernews.com/2026/12/nexi-breach-exposes-card-data-from.html
source: The Hacker News
kind: news
section: incidents
date: "2026-12-26"
published_at: "2026-12-26T08:47:44.000Z"
authors:
  - info@thehackernews.com (The Hacker News)
  - info@thehackernews.com (The Hacker News)
comments: null
tags:
  - nexi
  - data-breach
  - payment-cards
  - cvv
  - card-fraud
  - news
why_read: >-
  You will get the reported details of the Nexi intrusion, the transaction count, and the limits of
  what has been disclosed so far.
rank: 4
interest_score: 5.7
depth_score: 5
novelty_score: 7
utility_score: 5
scored: true
model: glm-5.3
---

Italian payments group Nexi has disclosed unauthorised access to its systems, detected on 10 December 2026. Unknown attackers harvested sensitive payment transaction data, including card details, from what the company calls a limited number of customers. The exposed data relates to about 42,000 transactions. In a small number of cases, the stolen records also included CVVs, the verification values used to authorise card-not-present payments.

Stolen card numbers can be cancelled and reissued. CVVs cannot be changed without replacing the physical card, so their presence in the stolen set makes fraudulent card-not-present use more feasible. It also raises questions about how verification values were captured, since they are not meant to persist after authorisation. Teams running payment infrastructure should check where full card data sits in memory, logs, and debug traces.

The disclosure so far is thin. Nexi has not said how the attackers gained access, how long they were present before detection on 10 December, or what remediation is under way. The transaction count comes from the report of the disclosure, and the company describes the affected customer base only as limited.
