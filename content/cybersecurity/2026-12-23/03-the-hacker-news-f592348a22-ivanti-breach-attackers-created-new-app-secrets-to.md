---
id: f592348a22
title: Ivanti breach attackers created new app secrets to retain Microsoft tenant access
original_title: Hackers Behind Ivanti Breach Signed In to Microsoft Tenants Using App Secrets They Created
url: https://thehackernews.com/2026/12/hackers-behind-ivanti-breach-signed-in.html
source: The Hacker News
kind: news
section: incidents
date: "2026-12-23"
published_at: "2026-12-23T08:06:55.000Z"
authors:
  - info@thehackernews.com (The Hacker News)
  - info@thehackernews.com (The Hacker News)
comments: null
tags:
  - ivanti
  - microsoft
  - credential-theft
  - app-secrets
  - incident-response
  - news
why_read: >-
  The original explains how Microsoft traced the intruders' later sign-ins to client secrets they
  created, and why rotation alone fails.
rank: 3
interest_score: 8
depth_score: 7
novelty_score: 8
utility_score: 9
scored: true
model: glm-5.3
---

Attackers who stole credentials from Ivanti's cloud service desk used them to enter customers' Microsoft environments. Microsoft said the intruders then created their own secrets for other applications in those tenants and signed in with them. The company matched key IDs recorded in later successful sign-ins to client secrets, tying subsequent access to credentials the attackers had generated.

The consequence is that replacing the stolen credentials alone leaves the attackers a way back in. Secrets they created remain valid until someone removes them, so tenants that only rotated the compromised Ivanti credentials may still be exposed. Defenders need to review every application registration and credential in affected tenants, not just the ones known to be stolen.
