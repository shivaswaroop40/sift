---
id: 1fd7ca48d1
title: Netflix built a unified inference service on Triton and the Open Inference Protocol
original_title: "Inference in Netflix’s Model Serving: From Classical ML to LLMs"
url: >-
  https://netflixtechblog.com/inference-in-netflixs-model-serving-from-classical-ml-to-llms-28ba6b9b08f1?source=rss----2615bd06b42e---4
source: Netflix Tech Blog
kind: blog
section: ai-and-ml
date: "2026-12-13"
published_at: "2026-12-11T17:01:03.000Z"
authors:
  - Netflix Technology Blog
comments: null
tags:
  - netflix
  - inference
  - model-serving
  - triton
  - open-inference-protocol
  - blog
why_read: >-
  The full post traces Netflix's path from classical ML to LLM inference on Triton and the Open
  Inference Protocol.
rank: 2
interest_score: 7.3
depth_score: 8
novelty_score: 7
utility_score: 7
scored: true
model: glm-5.3
---

Netflix's tech blog describes how model inference changed at the company. Inference used to run as a function call inside the same JVM as the rest of the model serving workflow, and that kept things simple. As models became more compute-heavy, the team hit limits, including runtimes that lacked what it needed. The post's subtitle says the end state is a unified serving service built on Triton and the Open Inference Protocol.

The starting point will be familiar. Inference inside the application runtime is simple until models get expensive, and Netflix says it hit that wall. Moving to a separate inference service with a standard protocol is the shape of the fix the subtitle points to. The excerpt cuts off mid-sentence, so the migration detail sits in the full post.
