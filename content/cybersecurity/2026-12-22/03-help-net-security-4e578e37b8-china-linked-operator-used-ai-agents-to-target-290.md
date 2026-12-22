---
id: 4e578e37b8
title: China-linked operator used AI agents to target 290 organizations
original_title: China-linked attackers used AI agents to target nearly 300 organizations
url: https://www.helpnetsecurity.com/2026/12/21/vapor-panda-artex-ai-attacks/
source: Help Net Security
kind: news
section: threat-research
date: "2026-12-22"
published_at: "2026-12-21T14:34:12.000Z"
authors:
  - Zeljka Zorz
comments: null
tags:
  - agentic-ai
  - artex
  - vapor-panda
  - china
  - identity-attacks
  - news
why_read: >-
  You get CrowdStrike's and Okta's full technical detail on the ARTEX campaign, including tooling,
  identity attacks and the mitigations that worked.
rank: 3
interest_score: 7.3
depth_score: 7
novelty_score: 8
utility_score: 7
scored: true
model: glm-5.3
---

CrowdStrike says a China-linked actor it calls Vapor Panda used the ARTEX agentic AI framework to target about 290 organizations in nearly 60 countries. It believes one person ran the campaign with roughly 200 short Chinese prompts. The agents turned those into more than 9,000 sessions and nearly 358,000 LLM calls. The DeepSeek bill for nine days of activity on one host came to between $1,400 and $2,800.

CrowdStrike says the scale came from the agents' speed and persistence, not the operator's skill, and that modestly resourced adversaries can likely afford campaigns of this size. It expects other China-nexus adversaries to adopt agentic frameworks within 12 months, increasing simultaneous intrusions and shortening the interval between initial access and domain compromise. Most intrusions began at internet-facing applications, then relied on stolen credentials and tunnels.

The reporting adds concrete identity attacks. At one telecom, the attackers pulled signed SAML responses from debug logs on two identity provider servers and used a stolen krbtgt hash to forge a golden ticket. Okta found that in every intrusion where a password gave access, MFA was not required in policy. The attackers then reset passwords and MFA factors on privileged accounts and used stolen API tokens to reach Office 365, cloud consoles, developer tools and VPNs.

CrowdStrike says revoking credentials, applying deny-all IAM policies and blocking at the web application firewall ended ARTEX's access. It advises disabling SAML debug logging, resetting the krbtgt password twice after suspected domain compromise, and blocking device code flow where it is not needed. Okta recommends blocking account registrations from disposable email domains and constraining token use by client and IP.
