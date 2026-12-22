---
id: 3b207167af
title: Microsoft discloses AI-assisted Storm-3429 campaign abusing Ivanti Entra ID credentials
original_title: Microsoft Links Ivanti Credential Abuse to Suspected AI-Assisted Storm-3429 Campaign
url: https://thehackernews.com/2026/12/microsoft-links-ivanti-credential-abuse.html
source: The Hacker News
kind: news
section: cloud-and-supply-chain
date: "2026-12-22"
published_at: "2026-12-22T02:28:11.000Z"
authors:
  - info@thehackernews.com (The Hacker News)
  - info@thehackernews.com (The Hacker News)
comments: null
tags:
  - ivanti
  - entra-id
  - storm-3429
  - credential-abuse
  - service-principals
  - news
why_read: >-
  Microsoft's initial description of Storm-3429 and the Ivanti credential abuse it involves, ahead
  of fuller guidance.
rank: 1
interest_score: 7.7
depth_score: 7
novelty_score: 8
utility_score: 8
scored: true
model: glm-5.3
---

Microsoft on Monday disclosed an AI-assisted campaign that has targeted Ivanti service principals and application integrations created under Entra ID tenants. The activity began on 19 December 2026 and is tracked as Storm-3429. Microsoft said the activity involved unauthorised access to and use of application credentials. The available text does not explain how those credentials were obtained.

Service principals and application integrations in Entra ID often hold long-lived credentials that sit outside the user sign-in monitoring most teams rely on. Abuse of these credentials can give an attacker access to connected services without compromising a user account. Teams running Ivanti integrations under Entra ID should inventory which application credentials exist and check for unexpected use.

The disclosure is truncated at the point where Microsoft describes what the credentials were used to access. There is no detail yet on the attack chain, any Ivanti patch, or Microsoft's recommended mitigations. Treat the AI-assisted label as Microsoft's characterisation rather than a demonstrated mechanism.
