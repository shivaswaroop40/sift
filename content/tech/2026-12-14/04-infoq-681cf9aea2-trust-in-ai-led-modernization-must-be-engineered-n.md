---
id: 681cf9aea2
title: Trust in AI-led modernization must be engineered, not inferred from output speed
original_title: >-
  Article: Engineering Trust into AI-Led Modernization: Evidence-Based Analysis, Explicit Standards
  and Bounded Agent Loops
url: >-
  https://www.infoq.com/articles/engineering-trust-ai-modernization/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: InfoQ
kind: news
section: ai-and-ml
date: "2026-12-14"
published_at: "2026-12-14T09:30:00.000Z"
authors:
  - Dominic Perry
  - Mohan Raj Murugesan
comments: null
tags:
  - ai-agents
  - modernization
  - legacy-code
  - guardrails
  - llm
  - news
why_read: >-
  You will get the concrete guardrail designs, from evidence-citation rules to rollback-on-failure
  loops, for running AI agents against legacy code.
rank: 4
interest_score: 6.7
depth_score: 7
novelty_score: 6
utility_score: 7
scored: true
model: glm-5.3
---

Two architects writing on InfoQ argue that trust in AI-led modernization has to be engineered into the process rather than inferred from the speed or quality of generated code. Drawing on work across a large software estate, they describe an AI skill that produced a standardized architecture document per repository in a few minutes, covering design patterns, technologies, APIs and security implementations.

Every AI-generated finding had to cite repository evidence or be explicitly marked as unknown. The authors say this made the analysis reviewable and stopped confident assumptions being presented as facts. They paired fixed reporting categories with an "other observations" catch-all, after finding that a strict template caused the analysis to miss things outside prescribed categories.

For agent-led development they recommend documenting architectural standards and approved exceptions, because without that context agents copy legacy patterns or remove justified exceptions that look inconsistent. In an ORM migration they capped repairs per file, broke on a repeated identical error, and rolled failures back to the last green commit. Reference discovery went to an AST parser and validation to linters and tests, leaving the LLM only the transformations that need reasoning and cutting token-heavy exploratory loops.

The piece is a capstone from the QCon Certified Architect Program and reflects one architecture team's experience. No measured outcomes are reported in the available text, so treat these mechanisms as practices that worked there rather than validated defaults.
