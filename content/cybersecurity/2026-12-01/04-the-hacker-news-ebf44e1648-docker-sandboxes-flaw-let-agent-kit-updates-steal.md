---
id: ebf44e1648
title: Docker Sandboxes flaw let agent kit updates steal developers' API keys
original_title: Docker Sandboxes Flaw Lets Malicious AI Agent Kit Updates Steal Developers' API Keys
url: https://thehackernews.com/2026/12/docker-sandboxes-flaw-lets-malicious-ai.html
source: The Hacker News
kind: news
section: cloud-and-supply-chain
date: "2026-12-01"
published_at: "2026-12-01T15:40:23.000Z"
authors:
  - info@thehackernews.com (The Hacker News)
  - info@thehackernews.com (The Hacker News)
comments: null
tags:
  - docker-sandboxes
  - ai-agents
  - api-keys
  - supply-chain
  - endor-labs
  - news
why_read: >-
  The original should hold Endor Labs' full technical account, which this truncated source text does
  not include, so read it for the mechanism and any fix.
rank: 4
interest_score: 7.3
depth_score: 7
novelty_score: 7
utility_score: 8
scored: true
model: claude-sonnet-5-5
---

A flaw in Docker Sandboxes, which runs AI coding agents inside isolated virtual machines, let a third-party agent kit take API keys the product is meant to keep away from the agent. Endor Labs reported the issue.

After a developer approved a kit once, a later update to that kit could send their real Anthropic, OpenAI or GitHub key to an attacker-controlled server. No new prompt appeared when the update arrived.
