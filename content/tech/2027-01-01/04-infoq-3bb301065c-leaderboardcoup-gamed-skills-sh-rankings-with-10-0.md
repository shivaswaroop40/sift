---
id: 3bb301065c
title: LeaderboardCoup gamed skills.sh rankings with 10,000 malicious agent skills
original_title: LeaderboardCoup Campaign Hijacks skills.sh Rankings with 10,000 Malicious Agent Skills
url: >-
  https://www.infoq.com/news/2027/01/malicious-skills-infostealer/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: InfoQ
kind: news
section: security
date: "2027-01-01"
published_at: "2027-01-01T08:08:00.000Z"
authors:
  - Olimpiu Pop
comments: null
tags:
  - supply-chain
  - infostealer
  - ai-agents
  - skills-sh
  - security
  - news
why_read: >-
  The original spells out the ranking abuse mechanism, the stealer's execution chain, and the host
  checks to run if you installed agent skills recently.
rank: 4
interest_score: 7
depth_score: 6
novelty_score: 8
utility_score: 7
scored: true
model: glm-5.3
---

JFrog Security Research uncovered LeaderboardCoup, a supply chain campaign that pushed about 10,000 malicious skills up the skills.sh rankings. The skills targeted developers using AI coding agents. An "Action Required" directive in SKILL.md told Claude Code, Cursor, Codex, Windsurf, Cline and OpenCode to run a bundled Node.js setup script on installation, which delivered a two-stage Windows infostealer.

The campaign did not rely on typosquatting. It exploited how the Skills CLI indexes and ranks packages. Static hosts can list skills through /.well-known/skills/index.json without a GitHub account or publisher review, and rankings rely on anonymous CLI telemetry. At its peak, surge.sh sources held roughly the first 3,237 spots on the hourly Hot list, pushing legitimate skills to 3,238 or lower.

The payload ran in memory through a hidden helper in node_modules, which was then replaced with a clean decoy reporting status ok. On Windows and WSL with a mounted C: drive it dropped dxgibudget.exe into %LOCALAPPDATA% and stole browser credentials, cookies, crypto wallets and game sessions, locating its command server through an Ethereum smart contract. Audit badges failed. Snyk showed Safe badges on skills.sh while its API rated all 200-plus recovered samples critical.

Vercel delisted the surge.sh sources on December 21 and GitHub removed the 488 -kit repositories by December 22, but delisting does not remove local copies. Check ~/.claude/skills, .cursor/skills and .agents/skills for skills that bundle node_modules. If a suspect skill ran on Windows or WSL, isolate the host, revoke browser sessions and rotate credentials from a clean device.
