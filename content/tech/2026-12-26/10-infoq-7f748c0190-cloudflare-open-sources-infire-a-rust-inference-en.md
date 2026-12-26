---
id: 7f748c0190
title: Cloudflare open-sources Infire, a Rust inference engine it will not use for new models
original_title: Cloudflare Infire is a Rust Inference Engine Designed for More Efficient GPU Utilization
url: >-
  https://www.infoq.com/news/2026/12/cloudflare-infire-rust-inference/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: InfoQ
kind: news
section: ai-and-ml
date: "2026-12-26"
published_at: "2026-12-26T10:00:00.000Z"
authors:
  - Sergio De Simone
comments: null
tags:
  - cloudflare
  - rust
  - inference
  - gpu
  - kv-cache
  - open-source
  - news
why_read: >-
  The original details Infire's prefill and decode split, its RDMA-based KV cache transfer, and why
  Cloudflare will not deploy new models on it.
rank: 10
interest_score: 6
depth_score: 6
novelty_score: 7
utility_score: 5
scored: true
model: glm-5.3
---

Cloudflare has open-sourced Infire, a Rust-based LLM inference engine built for Workers AI. It debuted with Llama 3.1-8B and later added Llama 4, Kimi K2.5 and Kimi K2.7 Code. On eight NVIDIA H200 GPUs running Kimi K2.7 Code, Cloudflare's internal benchmarks showed up to roughly 44% faster prefill and 14% faster decode than SGLang 0.5.18, with reduced time to first token.

Cloudflare found that running prefill and decode on the same GPU causes resource contention. Infire splits the work across a router that coordinates execution, a prefill server that builds the KV cache, and a decode server that generates output tokens. The servers run on dedicated machines with different hardware, and the KV cache moves directly between GPU memory over RDMA through Mooncake's Transfer Engine, avoiding intermediate CPU transfers. Prefill also gained pipeline parallelism by interleaving requests so different GPU stages work concurrently.

Infire does not support newer architectures or more advanced serving features, and Cloudflare will not use it for new deployments. It is released as a reference implementation for type-safe, memory-safe inference. Cloudflare notes that porting new models may be routine for its AI agents, but humans still need to prompt, review, test, deploy or monitor each change, and that human work adds up.
