---
id: 3537d1b0c2
title: Mixpanel resets all credentials after attacker exploits open source flaw in media upload endpoint
original_title: Mixpanel Resets Credentials in Response to Cyberattack
url: https://www.securityweek.com/mixpanel-resets-credentials-in-response-to-cyberattack/
source: SecurityWeek
kind: news
section: cloud-and-supply-chain
date: "2026-12-07"
published_at: "2026-12-07T12:00:38.000Z"
authors:
  - Ionut Arghire
comments: null
tags:
  - mixpanel
  - supply-chain
  - credential-reset
  - open-source
  - incident-response
  - saas
  - news
why_read: >-
  Read the original for the incident timeline and the credential rotation steps Mixpanel customers
  must follow to restore API access.
rank: 9
interest_score: 6
depth_score: 4
novelty_score: 7
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

Mixpanel says an attacker began exploiting a media upload endpoint on 26 November. The company spotted the activity on 30 November and blocked the attacker's IP address. External experts joined the investigation the next day. The cause was a vulnerability in third-party open source software used in its web application, which Mixpanel fixed on 1 December.

Mixpanel signed users out and reset credentials. It revoked all pre-incident API secrets and service account credentials for the export and query APIs, plus OAuth access for connected third-party applications. Cached content was purged. Old API secrets, GDPR tokens, OAuth tokens and service accounts will not be restored, so integrations must be rebuilt with new credentials.

Customers who use Mixpanel need to create new credentials and update every integration, because requests using the old ones will keep failing. The company says only a subset of customers was affected. It has not said how many, and it has not said whether any customer data was compromised. SecurityWeek has asked for more detail.
