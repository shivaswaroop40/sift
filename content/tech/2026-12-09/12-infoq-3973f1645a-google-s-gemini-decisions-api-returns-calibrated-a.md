---
id: 3973f1645a
title: Google's Gemini Decisions API returns calibrated answers in one pass, but forces a pick
original_title: >-
  Gemini Decisions API Answers Questions on Multimodal Inputs in Milliseconds without Generating
  Text
url: >-
  https://www.infoq.com/news/2026/12/gemini-decisions-api/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: InfoQ
kind: news
section: ai-and-ml
date: "2026-12-09"
published_at: "2026-12-08T20:49:00.000Z"
authors:
  - Hien Luu
comments: null
tags:
  - gemini
  - llm-routing
  - google-deepmind
  - api
  - calibration
  - latency
  - news
why_read: >-
  The original has the question types, the documented mitigations for forced choices, and the
  hands-on test results that show where confidence scores cannot be trusted.
rank: 12
interest_score: 6.3
depth_score: 6
novelty_score: 7
utility_score: 6
scored: true
model: claude-sonnet-5-5
---

Google DeepMind has released the Gemini Decisions API and its model, gemini-decision-1. It answers up to 1,000 yes/no, choice and score questions per request against one shared input of text, images, audio, video or PDFs. It scores candidate answers in a single forward pass and returns probabilities with a confidence score. Google reports median latency of 150 to 250 ms and a price of $0.10 per million input tokens, with no output charge.

The target is bounded decisions such as model routing, tool selection and policy checks, where code needs a value rather than prose. Latency is reported as nearly flat from 1 to 100 questions, and the shared input is billed once. These figures come from Google. Google also claims the model is nearly 5x cheaper than Gemini 3.5 Flash-Lite and has the lowest calibration error in its own benchmarks.

The limits are practical. A choice question always spreads probability across the options given, so off-topic input still lands on one, sometimes with high confidence. One walkthrough saw a weather question routed to technical support at 92%. A 54-call test saw off-topic inputs sent to "technical" at 0.64 to 0.84. A separate yes/no scope check scored the same inputs at 0.01 to 0.07.

Questions are evaluated independently and cannot see one another. There is no context caching, no Batch API, and no conversation-history or tool-call blocks, so multi-turn context must be serialised as text. Results depend heavily on wording. OpenAI released a similar Decisions API in October, which lacks native audio, video and PDF input.
