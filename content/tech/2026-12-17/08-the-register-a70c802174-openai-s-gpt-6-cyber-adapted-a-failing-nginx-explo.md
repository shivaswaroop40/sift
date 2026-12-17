---
id: a70c802174
title: OpenAI's GPT-6 Cyber adapted a failing NGINX exploit mid-run to achieve code execution
original_title: OpenAI floats a technique that makes exploits become more effective as they run
url: >-
  https://www.theregister.com/ai-and-ml/2026/12/16/openai-floats-a-technique-that-makes-exploits-become-more-effective-as-they-run/5316880
source: The Register
kind: news
section: security
date: "2026-12-17"
published_at: "2026-12-16T00:27:41.000Z"
authors:
  - Thomas Claburn
comments: null
tags:
  - openai
  - gpt-6-cyber
  - exploit-development
  - memory-safety
  - nginx
  - security
  - news
why_read: >-
  The original details the NGINX heap-leak test, the weird machine lineage from the 2011 paper, and
  OpenAI's plans for exploitability disclosure.
rank: 8
interest_score: 7
depth_score: 6
novelty_score: 8
utility_score: 7
scored: true
model: glm-5.3
---

OpenAI has proposed an exploitation technique it calls dynamic weird machine programming. An AI model sits in the exploit loop and rewrites the payload against the live target, using leaked runtime state such as heap contents. In a test on an NGINX HTTP/2 flaw that exposed live heap memory, the unassisted exploit halted on an unexpected byte and failed under testing. With GPT-6 Cyber reading the leak, mapping memory to the NGINX source and picking a new approach, the model-assisted exploit achieved code execution every time.

The name extends weird machine programming, described in a 2011 paper by Sergey Bratus and colleagues, where unintended computation is assembled from code fragments, CPU operations and program state. Return-oriented programming is one implementation. The dynamic version removes the need for a single exploit that works across every configuration. Socket CEO Feross Aboukhadijeh argues it could turn a much larger class of memory safety bugs into reliably exploitable remote code execution.

The consequence is triage. Vulnerabilities previously deprioritised because exploitation was hard, especially in internet-facing software, deserve a second look, because the breathing room from having no public exploit is eroding. OpenAI says it wants defenders to have time to patch, and plans to share exploitability assessments, guidance on the technique, and better flaw-fixing models. It points to its Daybreak plugin for Codex and its Daybreak Trusted Access program. The same vendor sells the models driving this pressure and the tooling to manage it.
