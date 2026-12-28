---
id: c1594d1b24
title: Pathbreak-audit flags AWS IAM roles that can grant themselves admin
original_title: Free open-source scanner finds AWS roles that can make themselves admin
url: https://www.helpnetsecurity.com/2026/12/28/pathbreak-audit-aws-privilege-escalation/
source: Help Net Security
kind: news
section: defence
date: "2026-12-28"
published_at: "2026-12-28T06:30:17.000Z"
authors:
  - Mirko Zorz
comments: null
tags:
  - aws
  - iam
  - privilege-escalation
  - open-source
  - least-privilege
  - news
why_read: >-
  The original details the ranking logic, the controls the scanner cannot see, and the 10 escalation
  paths a default run misses.
rank: 5
interest_score: 7
depth_score: 6
novelty_score: 7
utility_score: 8
scored: true
model: glm-5.3
---

Pathbreak has released pathbreak-audit, a free open-source tool that scans AWS IAM roles and users for permissions an attacker could use to escalate privileges. It reads an account's IAM policies, ranks each risky grant by severity, and pairs every finding with the least-privilege change that would remove it. On the bundled demo account it scanned seven principals, flagged four, and reported six direct findings plus three toxic combinations.

The tool matters because a principal allowed to edit IAM policies can often grant itself administrator access. It flags single permissions that are dangerous alone and pairs that are dangerous only together, which Pathbreak calls toxic combinations. iam:PassRole with lambda:CreateFunction gets its own line because neither permission stands out in a quick policy review. Data read and exfiltration checks are off by default so they do not bury escalation findings.

Treat the output as leads, not verdicts. The CLI does not resolve service control policies, permission boundaries, policy conditions or resource scoping, so a finding means the permission is present and abusable in isolation, not that it is guaranteed to reach admin in your account. The scan covers one account at a time, with no drift monitoring and no tracing of trust into other accounts.

Coverage is published, not claimed. Benchmarked against Datadog's pathfinding.cloud catalogue, a default run flags 81 of the 91 known AWS escalation paths. The 10 misses, about 11 percent, include some Amazon Bedrock AgentCore paths and a trust-policy rewrite. A clean report from a default run is silent on those. New checks ship in the pip package, so updating the tool adds them.
