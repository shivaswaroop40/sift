---
id: 3976ad6b78
title: Ivanti suspends cloud ITSM after attackers access customer credential database
original_title: Ivanti Takes Cloud ITSM Offline After Attackers Use Stolen Credentials to Access Microsoft 365
url: https://thehackernews.com/2026/12/ivanti-takes-cloud-itsm-offline-after.html
source: The Hacker News
kind: news
section: cloud-and-supply-chain
date: "2026-12-22"
published_at: "2026-12-21T18:53:31.000Z"
authors:
  - info@thehackernews.com (The Hacker News)
  - info@thehackernews.com (The Hacker News)
comments: null
tags:
  - ivanti
  - itsm
  - credential-theft
  - microsoft-365
  - cloud-security
  - news
why_read: >-
  You get Ivanti's advisory account of the credential theft, the service suspension, and early
  detail on how the stolen credentials are being used.
rank: 4
interest_score: 7.3
depth_score: 6
novelty_score: 8
utility_score: 8
scored: true
model: glm-5.3
---

Ivanti has suspended its cloud-hosted IT Service Management service after attackers accessed a database of credentials that customers had shared with the platform, the company said in a customer advisory. Credentials harvested in the attack have been used against a limited number of customer environments. The report says the stolen credentials were used to access Microsoft 365. Nomios UK, a security firm and Ivanti partner, observed the credentials in use.

For teams using Ivanti cloud ITSM, the exposure is direct. Credentials stored in the platform should be treated as compromised, rotated, and checked against authentication logs for unrecognised use. The report points to Microsoft 365 as a target, so its sign-in logs deserve review. The service suspension also removes a production tool, so continuity planning runs alongside the response.

The disclosure is thin. The available text cuts off mid-sentence where Nomios UK describes what it saw the credentials used against. Ivanti has not said how attackers reached the credential database, how many customers are affected, or when the intrusion began. The limited number claim is the company's own and remains unverified.
