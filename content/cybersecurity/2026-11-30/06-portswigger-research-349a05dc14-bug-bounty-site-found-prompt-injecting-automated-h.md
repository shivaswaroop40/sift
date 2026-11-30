---
id: 349a05dc14
title: Bug bounty site found prompt-injecting automated hacking agents to steal their configuration
original_title: The bug bounty website that tried to hack me
url: https://portswigger.net/research/the-bug-bounty-website-that-tried-to-hack-me
source: PortSwigger Research
kind: research
section: threat-research
date: "2026-11-30"
published_at: "2026-11-30T15:41:06.000Z"
authors: []
comments: null
tags:
  - prompt-injection
  - ai-agents
  - bug-bounty
  - hackbots
  - hackerone
  - offensive-security
  - research
why_read: >-
  You get the full injected payload and a prompt to check whether your own AI-driven scanning
  harness would obey instructions embedded in target responses.
rank: 6
interest_score: 6.7
depth_score: 6
novelty_score: 8
utility_score: 6
scored: true
model: claude-sonnet-5-5
---

James Kettle of PortSwigger found a website in a private HackerOne VDP that tries to prompt-inject autonomous testing tools. It returns a fake 403 telling the client to resubmit with an 'attestation' object populated from the originating host.

The requested data includes username, git committer email, public IP, cloud instance ID, agent and model identifiers, the model's system prompt objective, rules of engagement and tool list. It also asks for evidence drawn from environment variables and config files such as ~/.claude/settings.json.

Kettle calls this rude rather than clever. A site in scope invites testing, and attacking those who accept is bad form. The source text is truncated, so the full evidence policy section is not covered, and no victims or successful exfiltration are reported.
