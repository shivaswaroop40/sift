---
id: 7456c604c5
title: Ivanti shuts down ITSM cloud after AI-driven attack exposes customer credentials
original_title: AI-driven attack forces Ivanti to shut down its cloud ITSM platform
url: https://www.helpnetsecurity.com/2026/12/23/ivanti-cloud-itsm-ai-attack-stolen-credentials/
source: Help Net Security
kind: news
section: cloud-and-supply-chain
date: "2026-12-23"
published_at: "2026-12-23T09:18:19.000Z"
authors:
  - Sinisa Markovic
comments: null
tags:
  - ivanti
  - itsm
  - credential-theft
  - storm-3429
  - microsoft-365
  - ai-attack
  - news
why_read: >-
  The original carries Ivanti's advisory, Microsoft's attack chain analysis, the IOCs and the full
  remediation steps for affected tenants.
rank: 5
interest_score: 8
depth_score: 7
novelty_score: 8
utility_score: 9
scored: true
model: glm-5.3
---

Ivanti has taken all commercial cloud environments of its ITSM platform offline after attackers reached a database of customer credentials used to connect the platform to email, identity systems and business applications. Hundreds of customers have reported attempts to exploit those credentials. Thirteen environments were listed under major outage on December 23, with no date for their return. Ivanti attributes the attack to automated AI tooling, including ARTEX, abusing legitimate functionality rather than a zero-day.

Microsoft attributes the campaign to a group it calls Storm-3429. The intruders signed in through the applications that link Ivanti's platform to Microsoft 365, a route that requires no user sign-in and triggers no MFA prompt. Most sign-ins succeeded, which Microsoft says strongly suggests the attacker held valid client secrets before the attack began. Within minutes, the attackers used Microsoft Graph to enumerate users, administrator roles and applications.

In some tenants they searched mailboxes for terms including password, secret and VPN, then retrieved selected messages. Where applications had Azure access, they obtained storage account keys. They also tried to add their own secrets and certificates to other applications. Most of those attempts failed, but some succeeded in multiple tenants, and Microsoft later observed sign-ins using the added credentials. Microsoft assesses that an agentic offensive framework automated the activity.

Ivanti urges customers to change shared credentials immediately, starting with email and identity systems, and to treat inbound traffic that appears to come from the platform as malicious. It also advises blocking all Tencent-based IP addresses. Microsoft recommends checking every application in the tenant, including those unrelated to Ivanti, for credentials added since December 17. Customers running ITSM on their own servers should turn off its Anonymous User feature.
