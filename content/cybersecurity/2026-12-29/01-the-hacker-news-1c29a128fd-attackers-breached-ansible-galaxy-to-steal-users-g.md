---
id: 1c29a128fd
title: Attackers breached Ansible Galaxy to steal users' GitHub OAuth tokens
original_title: Hackers Breached Ansible Galaxy and Planted Code Targeting Users’ GitHub OAuth Tokens
url: https://thehackernews.com/2026/12/hackers-breached-ansible-galaxy-and.html
source: The Hacker News
kind: news
section: cloud-and-supply-chain
date: "2026-12-29"
published_at: "2026-12-29T03:17:05.000Z"
authors:
  - info@thehackernews.com (The Hacker News)
  - info@thehackernews.com (The Hacker News)
comments: null
tags:
  - ansible-galaxy
  - supply-chain
  - oauth-tokens
  - github
  - credential-theft
  - news
why_read: >-
  The original report from StepSecurity gives the full account of the intrusion and the
  credential-stealing collections.
rank: 1
interest_score: 7.3
depth_score: 7
novelty_score: 8
utility_score: 7
scored: true
model: glm-5.3
---

Attackers compromised Ansible Galaxy, the public registry where teams download shared Ansible automation code, and uploaded collections built to run on the registry's own servers and steal credentials, according to security company StepSecurity. The last of the malicious uploads queried Galaxy's database for users' GitHub OAuth tokens, the access keys created when someone signs in to Galaxy with a GitHub account.

The risk is not a malicious package running on downstream machines. The collections were built to execute on Galaxy's own servers, and the last one queried the registry's database for sign-in credentials. That turns a routine convenience, signing in with GitHub, into a credential exposure. Anyone who logs in to Galaxy with a GitHub account should revoke that OAuth grant and review what the linked account can reach.

The disclosure leaves key questions open. It does not say how the attackers gained access to Galaxy, how long the malicious collections were live, or whether any tokens were exfiltrated rather than only queried. Until those details emerge, the safe assumption for anyone with a linked GitHub account is that the token is at risk.
