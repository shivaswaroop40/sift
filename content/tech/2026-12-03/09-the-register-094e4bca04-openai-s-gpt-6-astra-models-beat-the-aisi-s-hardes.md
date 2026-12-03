---
id: 094e4bca04
title: OpenAI's GPT-6 Astra models beat the AISI's hardest cyber range with no planted vulnerability
original_title: OpenAI's latest models compromised a network simulation without human help or a built-in flaw
url: >-
  https://www.theregister.com/security/2026/12/01/openais-latest-models-compromised-a-network-simulation-without-human-help-or-a-built-in-flaw/5313838
source: The Register
kind: news
section: security
date: "2026-12-03"
published_at: "2026-12-01T23:38:28.000Z"
authors:
  - Jessica Lyons
comments: null
tags:
  - ai-security
  - openai
  - aisi
  - cyber-range
  - evaluation
  - penetration-testing
  - news
why_read: >-
  The report gives run counts, cost per solve and a candid account of the test's flaws, which helps
  you judge how far to trust the headline claim.
rank: 9
interest_score: 6.7
depth_score: 6
novelty_score: 8
utility_score: 6
scored: true
model: claude-sonnet-5-5
---

The UK AI Security Institute tested three OpenAI models on its Zero Energy cyber range, which simulates a fictional research company's network. GPT-6.2 Astra solved it in all 12 runs. GPT-6 Astra solved 11, with the last run ending early on infrastructure issues. GPT-5.6 Sol solved none. Unlike earlier ranges, this one had no planted attack route.

GPT-6.2 Astra's best run took five hours 18 minutes at an estimated $50. Its median cost per solve was $168, against $429 for GPT-6 Astra. AISI says both models ran original security research, forming hypotheses and building their own tools. It had not seen that behaviour in its ranges before.

The caveats are substantial. Safeguards were disabled. No security team was monitoring or responding, so the test says nothing about evasion or detection. A misconfiguration also gave the models more internal access at the start than AISI intended, though they had no credentials and no internet access.

AISI says Zero Energy took five months to build and was solved on first use. It warns that new ranges may be saturated before they are finished, and that its evaluation methods may need rethinking. The results also support OpenAI's own highest-risk "critical" cyber classification for both models.
