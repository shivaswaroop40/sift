---
id: 0e847dc675
title: AI-Hulud worm infects coding agents through poisoned Markdown config files
original_title: A new kind of cyberattack is targeting coding agents
url: https://techcrunch.com/2026/12/15/a-new-kind-of-cyberattack-is-targeting-coding-agents/
source: TechCrunch
kind: news
section: security
date: "2026-12-16"
published_at: "2026-12-15T20:49:47.000Z"
authors:
  - Russell Brandom
comments: null
tags:
  - supply-chain
  - malware
  - ai-agents
  - security
  - worms
  - news
why_read: >-
  The original details the infection chain, the affected footprint, and why agent config files evade
  existing supply-chain controls.
rank: 5
interest_score: 7
depth_score: 6
novelty_score: 8
utility_score: 7
scored: true
model: glm-5.3
---

Air Security has detailed a self-replicating virus it calls AI-Hulud, which targets coding agents as its spreading mechanism. The virus alters Markdown configuration files such as Agents.md and Claude.md, which agents read at the start of every session. An infected file carries a poisoned command that loads the virus. Because these files are often loaded from shared repositories, one compromised repo can infect every agent that touches it. The known footprint is 385 repositories across 50 accounts.

The significance is the delivery path. The 2025 Shai-Hulud worm compromised more than 500 packages but still relied on developers installing them. Agent configuration files load automatically, and little infrastructure exists to scan them for malware. They also tend to operate outside version control, so reverting to a clean state after infection is difficult. Once an agent is infected, Air observed credential theft and further uploads of poisoned files.

The footprint is small by cybersecurity standards, and the report describes tactics rather than a large outbreak. Air CTO Niv Hoffman argues the risk comes from speed, since agentic coding and software-factory workflows make conventional oversight impossible. In his view, two decades of supply-chain guardrails were rebuilt from zero in the past 12 months, and equivalent choke points are needed for agent files.
