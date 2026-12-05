---
id: 4dc1911532
title: Meta uses RAG-style retrieval over user history to improve ads ranking at lower compute cost
original_title: >-
  Meta Long Memory Search Modeling: How Meta Is Scaling Extended History Context for Ads
  Recommendation Modeling
url: https://engineering.fb.com/2026/12/04/ml-applications/meta-long-memory-search/
source: Meta Engineering
kind: blog
section: ai-and-ml
date: "2026-12-05"
published_at: "2026-12-04T18:56:54.000Z"
authors: []
comments: null
tags:
  - meta
  - ads-ranking
  - retrieval
  - vector-search
  - recommender-systems
  - latency
  - blog
why_read: >-
  You get a concrete example of retrieval design under a hard latency budget, including the
  chunking, quantisation and async indexing choices, though the figures are Meta's own and the
  excerpt cuts off.
rank: 8
interest_score: 6.7
depth_score: 7
novelty_score: 7
utility_score: 6
scored: true
model: claude-sonnet-5-5
---

Meta describes Long Memory Search Modeling, which treats a user's engagement history as an indexed document set and each ad request as a query. A retrieval model picks a small, relevant and non-redundant subset, which is passed to ranking models as embeddings, training examples or events. Meta reports a 1% click-through lift on Facebook Feed and Reels and a 1.2% conversion lift.

The claimed efficiency gain is 5-10x less compute than scaling history linearly. The default, LastN, keeps only recent events and applies the same cutoff to everyone. Meta says full histories cost linear to quadratic amounts to store, serve and process, which real-time ranking cannot afford.

Diversity is handled with Maximal Marginal Relevance. Candidates that duplicate already selected entries are penalised, so a recent interest, a recurring one and a long consideration cycle can all appear. Without this, near-copies of recent behaviour would crowd out older signals.

The serving design is the useful part for infrastructure readers. Daily history is chunked into weekly units, embeddings are quantised, search runs over a vector index, and indexing is done asynchronously before the request arrives. The excerpt is truncated, so detail on applications and evaluation is missing.
