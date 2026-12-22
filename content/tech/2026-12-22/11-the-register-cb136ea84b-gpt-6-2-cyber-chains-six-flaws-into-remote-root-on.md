---
id: cb136ea84b
title: GPT-6.2 Cyber chains six flaws into remote root on a network appliance
original_title: GPT-6.2 Cyber is really good at make-me-root exploit chains
url: >-
  https://www.theregister.com/security/2026/12/21/gpt-62-cyber-is-really-good-at-make-me-root-exploit-chains/5318047
source: The Register
kind: news
section: ai-and-ml
date: "2026-12-22"
published_at: "2026-12-21T21:18:51.000Z"
authors:
  - Jessica Lyons
comments: null
tags:
  - openai
  - exploit-chains
  - firmware
  - security
  - benchmarks
  - news
why_read: >-
  The original has the full benchmark comparison, Brockman's exploit examples and the Daybreak
  access rules.
rank: 11
interest_score: 6.3
depth_score: 5
novelty_score: 8
utility_score: 6
scored: true
model: glm-5.3
---

OpenAI has released GPT-6.2 Cyber, a security-focused model that analysed an unnamed vendor's network security appliance firmware and chained six vulnerabilities across the kernel and userspace into remote root access without credentials. OpenAI says the work needed little human input, often without source code or a working development environment, and that the model occasionally built its own emulators to run firmware, reproduce bugs and test its own patches. The company privately notified the vendor and is working with maintainers on fixes.

On ExploitBench Plus, OpenAI reports the model reached arbitrary code execution in Chrome's renderer in 82.7 percent of cases, against 63.5 percent for Gemini Titanium and 36.5 percent for Claude Mythos 5.2, using less than a fifth of the Gemini model's output tokens. The same model finds and fixes, so for anyone shipping compiled code or firmware it is both the threat and the audit tool.

OpenAI President Greg Brockman used the model to chain exploitable flaws in a popular operating system and a hardware security device, and to find remotely exploitable bugs in a travel router and a popular mobile phone, patching the router's firmware in the process. OpenAI also reports multiple flaws that let someone on an enterprise guest Wi-Fi network reach root on the underlying access point. The model traces program behaviour from a disassembler's output or raw bytes alone.

Every example comes from OpenAI's own announcement, and the affected vendor and devices are unnamed. Access is limited to Daybreak Red customers, OpenAI's early access programme for authorised offensive security work, via Amazon Bedrock. OpenAI also says it added safeguards limiting misuse against modern and post-quantum cryptography, and admits these can hinder legitimate mathematical research.
