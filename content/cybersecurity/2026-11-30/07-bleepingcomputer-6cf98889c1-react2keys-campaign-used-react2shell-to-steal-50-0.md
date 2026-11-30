---
id: 6cf98889c1
title: React2Keys campaign used React2Shell to steal 50,000 credentials from 400 organisations
original_title: AI-powered React2Keys campaign steals secrets from 400 organizations
url: >-
  https://www.bleepingcomputer.com/news/security/ai-powered-react2keys-campaign-steals-secrets-from-400-organizations/
source: BleepingComputer
kind: news
section: threat-research
date: "2026-11-30"
published_at: "2026-11-30T12:39:54.000Z"
authors:
  - Bill Toulas
comments: null
tags:
  - react2shell
  - nextjs
  - credential-theft
  - ai-abuse
  - cloudsek
  - certificate-transparency
  - news
why_read: >-
  The original has CloudSEK's campaign timeline, the full list of targeted secret types and its
  remediation advice, plus a link to an exposure-check tool.
rank: 7
interest_score: 6.7
depth_score: 5
novelty_score: 8
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

CloudSEK says a campaign it calls React2Keys exploited the React2Shell flaw (CVE-2025-55182) in React Server Components to take over unpatched Node.js and Next.js servers. Over ten days, from 9 to 19 November, it stole more than 50,000 credentials from at least 19,000 hosts at 400 organisations. The researchers gained access to the attacker's infrastructure and recovered a 1.9-million-line exfiltration log and a toolkit of over 900,000 files.

The attacker polled six public Certificate Transparency logs every three minutes, so a newly issued TLS certificate could become a scan target within minutes. Domains were fingerprinted for Next.js, and about 3% passed. Targeted secrets included AWS, Azure and Google Cloud credentials, AI API keys, Claude Code OAuth tokens, GitHub tokens, database credentials and crypto wallet keys.

AI services handled key validation. OpenRouter tested stolen keys against four Claude models, Azure AI Foundry checked Claude deployment access, and Gemini verified Google keys. Stolen Claude Code OAuth tokens were used to run AI requests billed to victims. Valid secrets were ranked by estimated value, with crypto credentials flagged for moving funds.

The attacker also planted an SSH key on compromised environments and used stolen cloud credentials to widen scanning. Patching alone does not end the exposure. CloudSEK advises rotating exposed credentials, auditing cloud identity and AI-platform usage, and checking for unauthorised SSH keys.
