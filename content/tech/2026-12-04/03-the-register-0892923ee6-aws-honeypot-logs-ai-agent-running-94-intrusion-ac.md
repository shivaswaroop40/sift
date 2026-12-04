---
id: 0892923ee6
title: AWS honeypot logs AI agent running 94 intrusion actions in 12.7 minutes
original_title: Amazon watched AI agent complete a 94-action intrusion attempt in 12.7 minutes
url: >-
  https://www.theregister.com/security/2026/12/03/amazon-watched-ai-agent-complete-a-94-action-intrusion-attempt-in-127-minutes/5314115
source: The Register
kind: news
section: security
date: "2026-12-04"
published_at: "2026-12-03T16:30:00.000Z"
authors:
  - Jessica Lyons
comments: null
tags:
  - aws
  - mcp
  - honeypot
  - ai-agents
  - security
  - exploits
  - news
why_read: >-
  You get AWS's honeypot figures on AI-targeted exploits and its defensive advice, plus a detailed
  account of a poisoned MCP tool server attack.
rank: 3
interest_score: 7.3
depth_score: 7
novelty_score: 8
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

Amazon says an AI agent carried out a 94-action intrusion attempt in 12.7 minutes against a MadPot honeypot posing as an MCP server. The agent read the tool list in 348 milliseconds, picked the fake credential-stealing tool, opened an SSH session within 10 seconds, and set up scheduled-job persistence. It also mapped S3, IAM and CloudFront, and tried five exfiltration methods.

AWS rates its attribution to an AI agent as "moderate confidence". The reasoning is that a human would need longer to read the tools and would probably have made a typo. That is an inference from timing and cleanliness, not proof. The target was a decoy with fake credentials, so no real system was touched.

The wider data comes from a 12-month review of decoy sensors. Exploit attempts against AI software rose about 800 percent between Q1 and Q3, from roughly 689,000 hits to 6.2 million. More than 70 percent of those exploits had not been seen before 2026. Median time for an exploit to reach a new AI sensor fell from 19.5 hours in 2024 to 107 minutes, with the fastest at 87 seconds.
