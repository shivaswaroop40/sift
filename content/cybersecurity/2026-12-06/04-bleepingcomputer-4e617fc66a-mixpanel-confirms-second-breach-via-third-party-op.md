---
id: 4e617fc66a
title: Mixpanel confirms second breach via third-party open-source flaw in its web app
original_title: Mixpanel discloses new security breach impacting customers
url: >-
  https://www.bleepingcomputer.com/news/security/mixpanel-discloses-new-security-breach-impacting-customers/
source: BleepingComputer
kind: news
section: cloud-and-supply-chain
date: "2026-12-06"
published_at: "2026-12-05T20:33:30.000Z"
authors:
  - Lawrence Abrams
comments: null
tags:
  - mixpanel
  - data-breach
  - supply-chain
  - open-source
  - api-security
  - oauth
  - news
why_read: >-
  The article lists the specific containment steps Mixpanel took and what it has so far refused to
  disclose, which helps you judge your own exposure as a customer.
rank: 4
interest_score: 5.7
depth_score: 4
novelty_score: 7
utility_score: 6
scored: true
model: claude-sonnet-5-5
---

Mixpanel has disclosed a new security incident that began earlier this week. Attackers exploited a vulnerability in third-party, open-source software used by its web application and gained unauthorised access to its systems. A subset of customers was affected. The company says the flaw has been patched and the attackers blocked.

Mixpanel signed out all users, rotated internal credentials and purged cached content so exposed data could not be reached. It disabled project API secret authentication for its export and query APIs, which now accept only service accounts. It also revoked OAuth access for connected third-party applications.

Mixpanel has not named the vulnerability, the number of affected customers or the data involved. It declined to answer these questions from BleepingComputer. Affected customers have been notified directly and told to watch for phishing emails requesting credentials or payment.

This follows a November 2025 breach caused by SMS phishing, which hit OpenAI and CoinTracker among others. Mixpanel disputed that data later used to extort PornHub came from that breach.
