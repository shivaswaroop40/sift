---
id: f1da155e5b
title: Canva cuts image-review AI costs by about 85 percent with a self-hosted Qwen3.5-4B model
original_title: Canva shrinks some AI costs by 85 percent by renting GPUs by the hour instead of paying for tokens
url: >-
  https://www.theregister.com/ai-and-ml/2026/12/03/canva-shrinks-some-ai-costs-by-85-percent-by-renting-gpus-by-the-hour-instead-of-paying-for-tokens/5314144
source: The Register
kind: news
section: ai-and-ml
date: "2026-12-03"
published_at: "2026-12-03T00:35:26.000Z"
authors:
  - Simon Sharwood
comments: null
tags:
  - llm
  - gpu
  - inference
  - cost-optimisation
  - qwen
  - canva
  - news
why_read: >-
  You get a concrete case of a narrow, high-volume classification job moving from per-token pricing
  to a small fine-tuned model on hourly GPUs, with latency numbers.
rank: 5
interest_score: 7
depth_score: 6
novelty_score: 7
utility_score: 8
scored: true
model: claude-sonnet-5-5
---

Canva has cut the cost of one AI workload by around 85 percent. The job is checking hundreds of thousands of library images a day against more than 30 content and quality criteria. It replaced paid model access with a custom model based on Alibaba's open weights Qwen3.5-4B, run on its own rented GPUs.

The Register says much of the saving came from renting GPUs by the hour rather than paying per token. Canva also reportedly reduced the GPU count and used 2023-era Lovelace hardware for some jobs instead of Blackwell. Median production latency fell from 3.5 seconds to 240 milliseconds.

The figures are loose. An engineer's LinkedIn profile claims $500k saved, which The Register reads as a fall from about $600,000 to roughly $90,000. That is an inference, not a published breakdown. The split between the cheaper model and the rental model is not given, and the report relies partly on unnamed understanding.
