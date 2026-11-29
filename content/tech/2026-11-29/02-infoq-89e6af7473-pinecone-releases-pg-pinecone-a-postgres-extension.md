---
id: 89e6af7473
title: Pinecone releases pg_pinecone, a Postgres extension that filters during vector search
original_title: Pinecone Introduces Open Source Vector Search Extension for PostgreSQL
url: >-
  https://www.infoq.com/news/2026/11/pinecone-postgresql-vector/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: InfoQ
kind: news
section: infrastructure
date: "2026-11-29"
published_at: "2026-11-29T08:08:00.000Z"
authors:
  - Renato Losio
comments: null
tags:
  - postgresql
  - pgvector
  - vector-search
  - pinecone
  - open-source
  - quantization
  - news
why_read: >-
  You get the index design, the reported recall and memory numbers against pgvector HNSW, and the
  list of competing Postgres vector extensions.
rank: 2
interest_score: 6.7
depth_score: 6
novelty_score: 7
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

Pinecone has released pg_pinecone, an Apache 2.0 PostgreSQL extension that adds vector search to existing pgvector columns without needing a Pinecone account. Its native engine uses an IVF index with RaBitQ quantization, compressing vectors to roughly one bit per dimension plus correction values. Filters are applied during the search, not after candidates are retrieved.

The target is a known pgvector weakness. With HNSW, filters run after nearest-neighbour retrieval, so a selective filter can discard most results. Queries then return fewer rows than requested, or need extra scans that add latency. Pinecone says its engine picks a strategy based on filter selectivity, using a filter column stored beside each row's quantized code.

Pinecone's figures come from its own benchmarks and are not independently verified. At 10% selectivity it reports 1.000 recall in 12.3 ms, against 0.920 recall at best in 5.9 ms for HNSW with iterative scans. On one million 768-dimension vectors it reports a 136 MB index against 2 GB for pgvector HNSW with half-precision vectors.

One commenter questioned how recall and latency hold up when tenant sizes vary widely. The extension also supports existing pgvector indexes and an optional remote engine that offloads search to Pinecone's managed service. VectorChord and Tiger Data's pg_vectorsearch compete in the same space.
