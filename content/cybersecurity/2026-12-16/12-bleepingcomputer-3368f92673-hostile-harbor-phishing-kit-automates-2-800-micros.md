---
id: 3368f92673
title: Hostile Harbor phishing kit automates 2,800 Microsoft 365 account takeovers
original_title: Phishing kit hijacks 2,800 Microsoft 365 accounts in automated attacks
url: >-
  https://www.bleepingcomputer.com/news/security/hostile-harbor-phishing-kit-hijacks-microsoft-365-accounts-in-seconds/
source: BleepingComputer
kind: news
section: threat-research
date: "2026-12-16"
published_at: "2026-12-15T16:18:25.000Z"
authors:
  - Bill Toulas
comments: null
tags:
  - phishing
  - microsoft-365
  - aitm
  - mfa-bypass
  - account-takeover
  - news
why_read: >-
  The Huntress analysis breaks down the full Hostile Harbor attack chain and lists the specific
  detections that catch it.
rank: 12
interest_score: 6.7
depth_score: 6
novelty_score: 7
utility_score: 7
scored: true
model: glm-5.3
---

A phishing kit called Hostile Harbor has automated more than 2,800 Microsoft 365 account takeovers across 265 organizations. Huntress researchers found the activity in September, with reports dating back to February. The kit's infrastructure overlaps with the RedLogin operation documented by Push Security, but Huntress says the tradecraft has developed significantly.

Once a victim approves an MFA prompt, the kit registers an attacker-controlled TOTP authenticator named NO_DEVICE. This can complete in 18 seconds, and the median follow-on sign-in was 3.5 minutes. The registration survives password resets and session revocation, so standard cleanup does not evict the attacker.

The kit relays credentials through residential proxies near the victim to bypass location-based Conditional Access. It registers applications in attacker-owned Microsoft tenants to generate legitimate authentication URLs, with 11 applications observed, each used for up to nearly two weeks. Roughly 80% of takeovers followed the fully automated path.

Huntress recommends phishing-resistant MFA such as FIDO2 keys and passkeys, Conditional Access policies, and OAuth app restrictions. Monitor for unexpected authenticator registrations, multiple sign-ins from one datacenter IP, and suspicious inbox rules. After a confirmed compromise, revoke all sessions, refresh tokens, and reset passwords.
