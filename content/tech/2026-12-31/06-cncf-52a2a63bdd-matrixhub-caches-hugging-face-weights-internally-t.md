---
id: 52a2a63bdd
title: MatrixHub caches Hugging Face weights internally to cut vLLM model loading
original_title: "Pull once, serve every replica: faster vLLM model loading with MatrixHub"
url: >-
  https://www.cncf.io/blog/2026/12/30/pull-once-serve-every-replica-faster-vllm-model-loading-with-matrixhub/
source: CNCF
kind: blog
section: infrastructure
date: "2026-12-31"
published_at: "2026-12-30T21:45:28.000Z"
authors:
  - Yiting Jiang
  - Software Engineer at DaoCloud
  - MatrixHub maintainer
comments: null
tags:
  - vllm
  - matrixhub
  - hugging-face
  - model-registry
  - inference
  - blog
why_read: >-
  The original gives a full walkthrough, from Compose or Helm install to a live vLLM request, with
  the exact commands and log output.
rank: 6
interest_score: 6.7
depth_score: 6
novelty_score: 7
utility_score: 7
scored: true
model: glm-5.3
---

MatrixHub, a CNCF Sandbox project, is an open source, self-hosted model registry that speaks the Hugging Face Hub API. Point HF_ENDPOINT at an internal instance and vLLM keeps the same repository names while weights come from a local cache. The first request pulls from upstream; every later replica reads over the internal network. In the post's example, 1.5 GB of Qwen3-0.6B weights arrived at 91 MB/s in 16.7 seconds.

The target problem is startup cost when an inference cluster scales out. Every new GPU node downloads the same model from the public Hub, and a 70B model often exceeds 130 GB, so each pull is slow and can saturate the cluster's outbound bandwidth. With the cache, ten replicas make ten reads from the internal network instead of ten internet downloads. Adoption cost is one environment variable; vLLM, SGLang and the hf CLI need no code changes.

Deployment is Docker Compose on a single host, with SQLite by default so there is no separate database, or a Helm chart on Kubernetes. The registry also serves isolated environments, where models arrive via hf or Git and the inference side works unchanged. Treat the speed-up figure with care. The 91 MB/s is measured, but the direct-download comparison, 9 MB/s and about three minutes, is an assumption for illustration, not a measurement.

Access control is per project, with roles, access tokens and robot accounts. Public projects let inference nodes pull without credentials, while private ones authenticate through hf auth login. The default admin account is admin/changeme, and the post says to change the password right away. The example uses release v0.2.0, with the web console on port 3001 for Compose and 30001 for the Helm NodePort.
