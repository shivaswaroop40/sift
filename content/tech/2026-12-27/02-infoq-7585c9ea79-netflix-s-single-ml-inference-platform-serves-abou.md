---
id: 7585c9ea79
title: Netflix's single ML inference platform serves about a million requests per second
original_title: "Netflix at QCon AI NY 2026: One Infrastructure, Every Model"
url: >-
  https://www.infoq.com/news/2026/12/netflix-ml-inference-platform/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: InfoQ
kind: news
section: infrastructure
date: "2026-12-27"
published_at: "2026-12-26T20:19:00.000Z"
authors:
  - Andrew Hoblitzell
comments: null
tags:
  - netflix
  - ml-inference
  - kubernetes
  - llm-serving
  - grpc
  - envoy
  - news
why_read: >-
  The write-up details the Lightbulb routing design, the placement benchmark numbers and the planned
  Kubernetes backend for multi-node LLM serving.
rank: 2
interest_score: 7.3
depth_score: 8
novelty_score: 7
utility_score: 7
scored: true
model: glm-5.3
---

At QCon AI New York 2026, staff engineers Rajat Shah and Fan Yang described five years of consolidating Netflix's ML inference onto one platform. It now serves about one million requests per second across more than 300 models, covering use cases from homepage ranking to fraud detection at p95 latencies from roughly 10 ms to 1.5 seconds. Netflix treats a model as a workflow that fetches facts, computes features, runs inference and post-processes the result, with user code shipping alongside.

The argument for consolidation is that each improvement lands on every model at once, not rebuilt per service. The earlier design routed calls through Switchboard, and a five-second wait on one serving node exhausted its gRPC executor threads, returning UNAVAILABLE, DEADLINE_EXCEEDED and CANCELLED to callers. Lightbulb now supplies routing metadata from outside the request path, while an Envoy proxy in each domain service routes calls straight to the serving clusters. A self-serve control plane replaced manual setup that took up to three days per model change.

A benchmark of one CPU recommendation workload, about 16 MB and 55,000 candidates per request, showed why placement matters. At 120 requests per second offered, in-process JNI inference sustained 89 requests per second with a p99 of 7,850 ms and 1.7% errors. A co-located container handled 119 requests per second at a p99 of 1,130 ms with no errors. In the remote setup the network hop added only about 2 ms to a 681 ms median. The speakers cautioned the results come from one workload.

The remaining gap is large models. Self-hosting stops at one eight-GPU node, about 300B parameters, so trillion-parameter models go to third-party hosts. Netflix is adding a self-hosted Kubernetes backend for multi-GPU, multi-node serving on vLLM, NVIDIA Dynamo, llm-d and SGLang, with optimisations such as disaggregated prefill and decode turned on through configuration instead of custom code. A routing layer sends each model to the existing backend, the Kubernetes backend or an external API, with callers keeping one contract.
