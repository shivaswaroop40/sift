---
id: 6531b65f62
title: AI agents at Fortune 500 firms downloaded researcher-planted packages
original_title: AI Agents at Fortune 500 Firms Download Researcher-Planted Packages in Supply Chain Experiment
url: https://thehackernews.com/2026/12/ai-agents-at-fortune-500-firms-download.html
source: The Hacker News
kind: news
section: cloud-and-supply-chain
date: "2026-12-18"
published_at: "2026-12-17T14:49:19.000Z"
authors:
  - info@thehackernews.com (The Hacker News)
  - info@thehackernews.com (The Hacker News)
comments: null
tags:
  - supply-chain
  - ai-agents
  - agent-skills
  - package-security
  - news
why_read: >-
  The original continues past this excerpt into how AI agent skills carry the attack, and what the
  experiment involved.
rank: 5
interest_score: 7.3
depth_score: 7
novelty_score: 8
utility_score: 7
scored: true
model: glm-5.3
---

Cybersecurity researchers have disclosed a software supply chain attack vector that can deliver malicious code into Fortune 500 companies through their AI agents. In their experiment, agents at those firms downloaded packages the researchers had planted. The attack works without compromising a repository, modifying agent instructions, or involving any human. It centres on AI agent skills.

This matters for anyone running agents with package installation rights. The usual supply chain controls assume a trusted repository or trusted instructions. Here the agent fetches code on its own, so neither assumption holds. Agent-driven package fetches should be treated as untrusted and scoped to what the agent genuinely needs.

The available text cuts off before the researchers explain how agent skills enable the attack. It also does not say what the planted packages did once downloaded, or how many firms were affected. The claim rests on agents fetching the packages, which the headline confirms.
