---
id: d5d3d81c74
title: Okta tracks AI-driven ARTEX attacks on US chipmakers and federal agencies
original_title: AI-powered ARTEX attacks target US chipmakers, federal agencies
url: >-
  https://www.bleepingcomputer.com/news/security/ai-powered-artex-attacks-target-us-chipmakers-federal-agencies/
source: BleepingComputer
kind: news
section: threat-research
date: "2026-12-22"
published_at: "2026-12-21T19:02:59.000Z"
authors:
  - Bill Toulas
comments: null
tags:
  - artex
  - okta
  - identity-attacks
  - mfa
  - oauth
  - china
  - news
why_read: >-
  You get Okta's full breakdown of the O-UNC-103 campaign, including the identity misconfigurations
  exploited and the indicators of compromise.
rank: 12
interest_score: 5.3
depth_score: 4
novelty_score: 7
utility_score: 5
scored: true
model: glm-5.3
---

Okta Threat Intelligence is tracking an AI-powered campaign that uses the ARTEX offensive framework against US semiconductor designers, foundries, federal regulators, and media organisations. The cluster, named O-UNC-103, is believed to serve China's interests. Attacks began in early November against the semiconductor industry, then shifted to media and publishing, with the latest activity on 11 December.

The compromises rely on identity gaps rather than novel exploits. Initial access came from exposed valid credentials or API and session tokens, likely stolen through malware or supply-chain attacks. In every successful intrusion where a password was used, MFA was not required by policy. Okta calls compromised privileged credentials the most common feature across all compromise events.

Once inside, AI agents created new accounts for persistence and reset passwords and MFA factors on privileged accounts to lock out legitimate administrators. They harvested OAuth client secrets and probed web applications for OAuth 2.0 misconfigurations, including open redirects, insecure grant types, and improper JWT signature validation. Okta observed access to Microsoft 365, cloud management consoles, developer tools, CI/CD systems, databases, and VPNs.

Evidence of AI involvement includes sessions started on one operating system and completed on another within seconds. Okta found infrastructure and TTP overlaps with the Chinese group Vapor Panda but does not hold high confidence in that attribution. It named no victims and did not confirm whether data was stolen.
