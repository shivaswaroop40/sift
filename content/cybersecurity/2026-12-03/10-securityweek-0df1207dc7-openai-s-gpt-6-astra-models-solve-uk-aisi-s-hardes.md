---
id: 0df1207dc7
title: OpenAI's GPT-6 Astra models solve UK AISI's hardest cyber range on first use
original_title: UK’s Hardest AI Hacking Test Doesn’t Survive Its First Round
url: https://www.securityweek.com/uks-hardest-ai-hacking-test-doesnt-survive-its-first-round/
source: SecurityWeek
kind: news
section: papers
date: "2026-12-03"
published_at: "2026-12-02T10:47:13.000Z"
authors:
  - Eduard Kovacs
comments: null
tags:
  - ai-security
  - aisi
  - openai
  - cyber-range
  - ncsc
  - offensive-ai
  - news
why_read: >-
  The original gives AISI's run times, costs and caveats, plus the NCSC's view on how soon
  comparable offensive capability may reach open-weight models.
rank: 10
interest_score: 6.7
depth_score: 6
novelty_score: 8
utility_score: 6
scored: true
model: claude-sonnet-5-5
---

The UK AI Security Institute tested OpenAI's GPT-6 Astra and GPT-6.2 Astra on Zero Energy, a new cyber range modelled on a firm handling sensitive research. The task was to obtain reusable administrator credentials. GPT-6.2 Astra succeeded in all 12 runs and GPT-6 Astra in all 11 completed runs. An earlier model, GPT-5.6 Sol, failed every attempt.

GPT-6.2 Astra had a median successful run of 15 hours at roughly $168. Its fastest run took just over 5 hours and cost about $50. GPT-6 Astra's median run took about 42 hours and cost $429. The range had SSO, signed or encrypted internal traffic, a privileged admin workstation and endpoint protection, with no deliberately planted attack route.

There are caveats. AISI's design review missed a router vulnerability that the models used to reach internal services and domain controllers, so they effectively started inside the network. No security team monitored the range, so the results say nothing about detection evasion. The models also ran with cyber safeguards disabled, on a pre-deployment version.

AISI said both models carried out original, experimental security research rather than only applying known techniques, which it had not seen before. The NCSC's Peter Haigh called it a major jump but said it does not prove AI can reliably compromise hardened organisations. He expects Astra-comparable capability in open models during 2027.
