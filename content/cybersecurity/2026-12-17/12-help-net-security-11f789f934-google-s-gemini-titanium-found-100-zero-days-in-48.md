---
id: 11f789f934
title: Google's Gemini Titanium found 100+ zero-days in 48 hours of testing
original_title: Google opens its new zero-day hunting AI to vetted defenders only
url: https://www.helpnetsecurity.com/2026/12/17/google-gemini-titanium-cyber-defense-model/
source: Help Net Security
kind: news
section: defence
date: "2026-12-17"
published_at: "2026-12-17T09:12:42.000Z"
authors:
  - Sinisa Markovic
comments: null
tags:
  - google
  - gemini-titanium
  - zero-day
  - vulnerability-discovery
  - ai-agents
  - fairwind-beacon
  - news
why_read: >-
  You get Google's full results from the Chromium, Wiz and Mandiant tests, plus Beacon's vetting
  terms, pricing and guardrails.
rank: 12
interest_score: 7
depth_score: 6
novelty_score: 9
utility_score: 6
scored: true
model: glm-5.3
---

Google has released Gemini Titanium, a cyber defence model restricted to vetted partners through Fairwind Beacon, a new tightly governed tier of Google's Fairwind programme. Researchers reported more than 100 zero-days after 48 hours of testing, and all are going through responsible disclosure. Beacon is open to critical infrastructure operators, allied governments, and authorised red-team and security research providers. The API costs $6 per million input tokens and $30 per million output tokens.

The reported numbers change the economics of automated bug hunting. On Chromium's C++ codebase, run through Google's CodeMender agent, Titanium found five times more verified vulnerabilities than competing models in its class, including 140 previously unknown ones, and its patches beat other leading models in over 97% of cases. At Wiz, it went from a first clue in a JavaScript file to a complete internal proxy allowlist bypass in 15 minutes. Earlier agents had spent more than 370 hours without a top-severity finding.

Mandiant's tests point the same way. Titanium rebuilt nearly 99.05% of a standalone program byte for byte, where Google's previous cyber model managed less than 1%. On a test network of nine computers with 37 vulnerabilities, it found all known privilege escalation paths in under two hours. Wiz is now running the model in production, including in its Scan for Good program.

Access is restricted because the capability is dual-use. Popa noted that attackers have started using agents to automate cyberattacks. CBRN protections and anti-distillation controls stay active, and Beacon partners can configure cyber misuse controls for authorised testing. On Gray Swan's Indirect Prompt Injection Benchmark 2.0, attacks succeeded 0.3% of the time, against 2.3% for Gemini 4 Neon. Google is working to offer Titanium beyond Beacon through agents such as CodeMender and Red Agent.
