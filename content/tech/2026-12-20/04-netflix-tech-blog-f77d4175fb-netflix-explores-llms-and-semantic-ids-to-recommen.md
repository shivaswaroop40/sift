---
id: f77d4175fb
title: Netflix explores LLMs and semantic IDs to recommend new shows
original_title: Generative Recommendation at Netflix with Semantic IDs
url: >-
  https://netflixtechblog.com/generative-recommendation-at-netflix-with-semantic-ids-8626c8d802f4?source=rss----2615bd06b42e---4
source: Netflix Tech Blog
kind: blog
section: ai-and-ml
date: "2026-12-20"
published_at: "2026-12-19T11:16:31.000Z"
authors:
  - Netflix Technology Blog
comments: null
tags:
  - netflix
  - recommendations
  - cold-start
  - llms
  - semantic-ids
  - blog
why_read: >-
  The original lays out Netflix's approach to cold-start recommendation using an LLM and semantic
  IDs.
rank: 4
interest_score: 6.3
depth_score: 7
novelty_score: 7
utility_score: 5
scored: true
model: glm-5.3
---

Netflix's tech blog has published a post on generative recommendation built around semantic IDs. The motivating problem is cold-start. A newly released show arrives with a synopsis, a cast and story metadata, but little viewing history. That makes finding the right audience harder for a recommender. The team says it is exploring how a large language model can help, though the excerpt cuts off before saying how.

Cold-start items are a persistent problem in production recommenders, and not only in video. Any platform that adds items faster than it gathers interactions on them faces the same gap between rich metadata and sparse behaviour. For practitioners, the notable signal is the pairing of a generative model with semantic IDs, which the title presents as the core of the approach.

The available text is short. It sets out the motivation and stops before describing how the semantic IDs are built, how the model is trained, or whether the approach improves on the existing recommender. Read it as a statement of direction, not a validated result.
