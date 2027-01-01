---
id: 907f243133
title: Cross-tenant flaw in Foxit Admin Console let attackers access customer credentials
original_title: Foxit Confirms Admin Console Breach, Urges Microsoft Entra Users to Revoke App Secrets
url: https://thehackernews.com/2027/01/foxit-confirms-admin-console-breach.html
source: The Hacker News
kind: news
section: incidents
date: "2027-01-01"
published_at: "2027-01-01T07:02:29.000Z"
authors:
  - info@thehackernews.com (The Hacker News)
  - info@thehackernews.com (The Hacker News)
comments: null
tags:
  - foxit
  - cross-tenant
  - microsoft-entra
  - sso
  - credentials
  - news
why_read: >-
  The advisory gives the attack mechanism, what was accessed, and Foxit's instruction to Entra users
  to revoke app secrets.
rank: 2
interest_score: 7.7
depth_score: 7
novelty_score: 8
utility_score: 8
scored: true
model: glm-5.3
---

Foxit has disclosed a coordinated cyber attack against its systems, including Foxit Admin Console. Attackers exploited a cross-tenant authorization vulnerability in the console and accessed certain customer integration settings and credentials. The disclosure followed reports of mass malicious sign-ins to Foxit PDF SSO applications. Foxit is urging Microsoft Entra users to revoke app secrets.

This matters to any organisation running Foxit PDF SSO through Microsoft Entra. The instruction to revoke app secrets indicates the accessed credentials include those used for single sign-on. Until they are rotated, the malicious sign-ins already observed can continue. A cross-tenant authorization flaw also means the console did not enforce tenant isolation, so the compromise was not limited to Foxit's own environment.

The disclosure is thin on scope. The excerpt does not state how many customers were affected, how long attackers held access, or which integrations were exposed. Treat the revocation advice as a minimum. Reviewing Entra sign-in logs for the Foxit service principal would show whether your tenant was among the malicious sign-ins.
