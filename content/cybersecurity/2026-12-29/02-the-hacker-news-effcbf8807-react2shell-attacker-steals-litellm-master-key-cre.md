---
id: effcbf8807
title: React2Shell attacker steals LiteLLM master key, creates $1 million virtual key
original_title: React2Shell Attacker Steals LiteLLM Master Key, Creates Virtual Key With $1 Million Budget
url: https://thehackernews.com/2026/12/react2shell-attacker-steals-litellm.html
source: The Hacker News
kind: news
section: threat-research
date: "2026-12-29"
published_at: "2026-12-28T16:27:40.000Z"
authors:
  - info@thehackernews.com (The Hacker News)
  - info@thehackernews.com (The Hacker News)
comments: null
tags:
  - litellm
  - credential-theft
  - ai-gateways
  - master-key
  - ai-security
  - news
why_read: >-
  The original article details both operators' routes into LiteLLM and how the stolen master key was
  used.
rank: 2
interest_score: 7.3
depth_score: 7
novelty_score: 8
utility_score: 7
scored: true
model: glm-5.3
---

Researchers at Lupovis have disclosed two campaigns that compromise LiteLLM deployments through different routes. Both target the AI provider credentials stored in the gateways. The activity involved two operators and two entry points, but both routes ended at the same database table. In one campaign, an attacker tracked as React2Shell stole the LiteLLM master key and created a virtual key with a $1 million budget.

LiteLLM gateways store credentials for AI providers, which makes the gateway database and its master key high-value targets. The $1 million virtual key shows the scale of abuse a stolen master key enables. Engineers running LiteLLM in production should check how master keys are stored, who can create virtual keys, and whether key creation events are logged and alerted on.

The excerpt stops short, so the two entry points and the second operator are not described in the available text. What is clear is the shared objective. Both operators, working separately, ended at the same database table inside LiteLLM. That convergence points to the credentials table as the prize, whatever the route in.
