---
id: e1984131e1
title: Critical Keycloak flaw lets attackers hijack accounts without passwords or MFA
original_title: Critical Keycloak flaw reportedly exploited to hijack accounts
url: >-
  https://www.bleepingcomputer.com/news/security/critical-keycloak-flaw-reportedly-exploited-to-hijack-accounts/
source: BleepingComputer
kind: news
section: vulnerabilities
date: "2026-12-21"
published_at: "2026-12-21T03:53:54.000Z"
authors:
  - Lawrence Abrams
comments: null
tags:
  - keycloak
  - authentication-bypass
  - identity-brokering
  - account-takeover
  - cve-2026-127227
  - news
why_read: >-
  The original details the broken identity brokering mechanism, the affected Red Hat and upstream
  versions, and the suspected incidents under investigation.
rank: 1
interest_score: 7.7
depth_score: 6
novelty_score: 8
utility_score: 9
scored: true
model: glm-5.3
---

A critical Keycloak authentication bypass, CVE-2026-127227, carries a severity score of 9.6 and was disclosed on December 15 alongside security updates. The flaw sits in identity brokering, where Keycloak records that a login succeeded but fails to track which user was authenticated. An attacker with a valid account at a configured external provider can sign in as themselves and be logged in as another user, including an administrator. No victim interaction, password, or MFA device is needed.

Keycloak centralises authentication and single sign-on, so one compromised account can open multiple connected applications with the victim's privileges. A realm administrator compromise is worse, allowing changes to authentication settings, user management, and access permissions. A proof-of-concept exploit is public. Incident responders are investigating attacks where the flaw is suspected to have provided initial access, but Keycloak's limited logging has made it hard to confirm whether it was used.

CERT-EU warned on December 17 that deployments using external identity brokering are affected, including Red Hat builds of Keycloak 26.4 and 26.6 and Red Hat Single Sign-On 7.6. The fix is in upstream Keycloak 26.8.3, and the full range of affected upstream versions is not established. Evidence of active exploitation is thin. A Hacker News post claiming it provided no evidence and was retitled.
