---
id: 73e0479e5c
title: Cloudflare cuts p95 TTFT 51.9% by splitting tokenization and vision encoding
original_title: "Beyond prefill-decode: scaling open-weight multimodal LLMs with TEPD disaggregation"
url: https://blog.cloudflare.com/tepd-disaggregation/
source: Cloudflare Blog
kind: blog
section: ai-and-ml
date: "2026-12-24"
published_at: "2026-12-23T20:11:04.000Z"
authors:
  - Kaushik Chatterjee
comments: null
tags:
  - llm-inference
  - disaggregation
  - cloudflare
  - multimodal
  - kv-cache
  - latency
  - blog
why_read: >-
  The post details the TEPD architecture, its caching layers, and the benchmarks behind the 51.9%
  TTFT reduction on Cloudflare's DeepSeek deployment.
rank: 4
interest_score: 7
depth_score: 8
novelty_score: 7
utility_score: 6
scored: true
model: glm-5.3
---

Cloudflare has extended the prefill-decode disaggregation it already uses by splitting tokenization and vision encoding into independently scalable services, an architecture it calls tokenize-encode-prefill-decode (TEPD). It implemented and benchmarked the design on its DeepSeek-V4.1-Flash-1214 deployment. The tokenizer service runs entirely on CPUs, and four single-GPU encoder replicas serve the whole production deployment. In production, p95 time to first token fell 51.9% while the service handled 24.2% more prompt tokens per second.

The gains come from removing bottlenecks that monolithic serving creates. Tokenization is CPU-intensive, and most open source engines such as vLLM default to a single tokenizer worker, so one large request can delay every request queued behind it while GPUs sit idle. Vision encoders hold GPU memory that competes with the KV cache, forcing a trade-off between supporting large multimodal inputs and keeping cache capacity. Separate pools also isolate encoder failures, which can otherwise take a prefill pod out of service for minutes while model weights reload.

The split also closes a caching gap. Cloudflare shares KV cache across prefill pods with Mooncake, but image preprocessing and vision encoding caches were local to each pod, so a request routed elsewhere repeated that work even when its conversation history was already in the distributed cache. With TEPD, routing is KV cache-aware without session affinity hints, and cached requests skip redundant image preprocessing and encoding. The numbers cover one deployment; Cloudflare plans to roll the architecture out to all models but has published results only for DeepSeek-V4.1-Flash-1214.
