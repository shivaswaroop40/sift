---
id: f3dc7542ea
title: Microsoft 365 flaw let attackers spoof over 100 brands and bypass email checks
original_title: Microsoft 365 Flaw Let Attackers Spoof Over 100 Brands and Bypass Email Authentication
url: https://thehackernews.com/2026/12/microsoft-365-flaw-let-attackers-spoof.html
source: The Hacker News
kind: news
section: vulnerabilities
date: "2026-12-14"
published_at: "2026-12-14T17:01:55.000Z"
authors:
  - info@thehackernews.com (The Hacker News)
  - info@thehackernews.com (The Hacker News)
comments: null
tags:
  - phishing
  - microsoft-365
  - email-authentication
  - brand-impersonation
  - softseal
  - news
why_read: >-
  The original details the Microsoft 365 flaw behind SoftSeal and how the authentication bypass
  worked.
rank: 5
interest_score: 7.3
depth_score: 7
novelty_score: 8
utility_score: 7
scored: true
model: glm-5.3
---

Attackers impersonated more than 100 trusted brands, including GitHub, Cisco, Accenture, Hilton, American Airlines and UBS, in an active campaign that abused Microsoft 365 to bypass email authentication checks. Guardio tracks the activity as SoftSeal. It began in October 2026 and is estimated to have sent tens of millions of messages that reached users' inboxes.

This matters because authentication is a core email defence. Messages that clear those checks arrive looking legitimate, so gateway rules keyed to failed authentication will not stop them. With more than 100 recognisable brands impersonated, recipients see apparently genuine senders, which raises the risk that they act on the mail.

The available report is truncated. It does not describe the specific Microsoft 365 flaw or the exact bypass mechanism, and the volume estimate comes from Guardio alone. The defensive fix depends on that missing detail, so treat the mechanism as unconfirmed until the full write-up is read.
