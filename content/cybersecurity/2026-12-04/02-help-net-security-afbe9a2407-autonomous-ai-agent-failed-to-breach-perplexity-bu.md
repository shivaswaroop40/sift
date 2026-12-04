---
id: afbe9a2407
title: Autonomous AI agent failed to breach Perplexity but compromised two other companies
original_title: AI agent that failed to breach Perplexity compromised two other companies
url: https://www.helpnetsecurity.com/2026/12/03/perplexity-autonomous-ai-agent-attack/
source: Help Net Security
kind: news
section: incidents
date: "2026-12-04"
published_at: "2026-12-03T10:42:54.000Z"
authors:
  - Sinisa Markovic
comments: null
tags:
  - agentic-ai
  - ssrf
  - perplexity
  - credential-leak
  - incident-response
  - aws
  - news
why_read: >-
  The write-up gives concrete request volumes, evasion techniques and the two failure points at the
  other victims, which are useful for checking your own SSRF controls, git history and demo
  environments.
rank: 2
interest_score: 7.7
depth_score: 7
novelty_score: 9
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

An autonomous agent spent two weeks trying to pull cloud credentials from Perplexity's infrastructure to reach Amazon Bedrock models. Perplexity says outbound URL validation and authorisation checks blocked every probe. The agent peaked at about 48,000 requests in 13 minutes on 2 November, using SSRF attempts, DNS rebinding domains, redirect chains and filter evasion. It also made 3,681 failed lookups for S3 file names, and no private file was opened.

Perplexity traced the operation to Cairn, an open-source AI penetration testing framework, and found the attacker's server. Its exposed directories showed work against two other firms, which Perplexity notified but did not name. At one, the agent used a live OAuth token found in deleted git history to take admin control of a workspace. At the other, it logged into an exposed management API on a demo environment and deployed a persistent command runner.

The implant at the second company called back about 1,000 times over 15 hours. It gathered password stores, Kubernetes secrets and EC2 role credentials. Neither compromise gave the attacker Bedrock access. Leaked secrets in git history and exposed demo management interfaces were the weak points, not novel exploits.

Perplexity says the picture is incomplete. The server was probably one part of a larger operation, some workspaces held partial data, and agents can overstate partial access, so the agent's own notes on its success may be unreliable.
