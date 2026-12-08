---
id: 0136ad895e
title: Charset mismatches let blocked payloads slip past LLM pipeline scanners
original_title: >-
  What You Scan Is Not What You Consume: Charset-Induced Smuggling in LLM Application Pipelines
  (Extended Version)
url: https://arxiv.org/abs/2612.10582
source: arXiv cs.CR
kind: paper
section: threat-research
date: "2026-12-08"
published_at: "2026-12-08T05:00:00.000Z"
authors:
  - Zhongpu Chen
  - Rujin Liang
  - Zhenzhu Chen
  - Long Shi
  - Bin Yao
  - Jinsheng Ba
comments: null
tags:
  - llm-security
  - charset
  - prompt-injection
  - content-scanning
  - supply-chain
  - agent-skills
  - paper
why_read: >-
  The full paper should show the three charset gaps, the audited systems and the mojibake detector
  design, which you can check against your own scanning and ingestion path.
rank: 8
interest_score: 7
depth_score: 7
novelty_score: 7
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

Researchers audited more than 20 systems, including SkillSpector and LlamaIndex, across 13 charsets such as UTF-16 and GBK. They found three charset-processing gaps between security scanners and the downstream components that consume the content. In these cases the scanner and the consumer read the same bytes differently.

They built PoisonedChar, a framework that generates smuggling payloads through three attack vectors based on these gaps. In several evaluated settings, more than 80% of inputs blocked in plain text were allowed once PoisonedChar had transformed them. The abstract does not say which settings or systems produced that figure.

This matters because knowledge bases and agent skills are often vetted by a scanner before an LLM application ingests them. If the scanner decodes content differently from the consumer, the check does not cover what the model finally sees. The paper describes this as a widespread violation of the principle that what you scan is what you consume.

The authors also propose countermeasures. These are a lightweight mojibake detector and general design principles for charset handling in scanners and pipelines. The abstract gives no detail on detector accuracy or deployment cost, so its practical value is unconfirmed.
