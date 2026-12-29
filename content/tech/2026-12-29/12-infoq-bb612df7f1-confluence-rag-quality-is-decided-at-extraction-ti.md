---
id: bb612df7f1
title: Confluence RAG quality is decided at extraction time, not at embedding time
original_title: "Article: Feeding Enterprise Knowledge Into RAG Systems: From Confluence to Markdown to AI Search"
url: >-
  https://www.infoq.com/articles/feeding-enterprise-knowledge-rag-systems/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: InfoQ
kind: news
section: ai-and-ml
date: "2026-12-29"
published_at: "2026-12-29T11:00:00.000Z"
authors:
  - Gabor Koos
comments: null
tags:
  - rag
  - confluence
  - markdown
  - go
  - mcp
  - retrieval
  - news
why_read: >-
  The original walks through the crawler design, the ADF-to-Markdown conversion and the output
  contracts behind each of the three Go tools.
rank: 12
interest_score: 6.3
depth_score: 7
novelty_score: 5
utility_score: 7
scored: true
model: glm-5.3
---

Gabor Koos describes building a three-part Go pipeline that turns a Confluence space into interlinked Markdown for both human search and RAG ingestion. Confluence Cloud serves pages as Atlassian Document Format, a typed JSON tree, through a REST API that is mid-migration between incompatible v1 and v2 versions, which forces a hybrid client design. The crawler runs a breadth-first traversal over internal links with a visited set, bounded concurrency, rate limiting and retries applied at the HTTP transport layer.

The central claim is that RAG quality is decided before embeddings, at extraction time. A page that is never crawled cannot be retrieved by any embedding model. Broken links lose navigation context, and missing provenance leaves answers ungrounded. Existing Confluence exports in HTML, PDF or Word carry navigation noise or lose the structure that chunking needs, while most RAG-oriented connectors ingest straight into a store and skip a stable local file layer.

Each layer has a strict output contract. Extraction writes Markdown files and metadata.json. The indexer chunks documents, computes embeddings and writes a SQLite database that serves lexical, vector and hybrid retrieval. A third tool exposes that retrieval as MCP tools for assistant clients. The boundaries let each stage be tested, debugged and replaced independently, and stable filenames, deterministic front matter and incremental updates separate a proof of concept from an operable pipeline.

The piece is a first-hand build account rather than a measured study. Code samples are simplified for readability, and the case for better retrieval rests on the extraction argument rather than on reported benchmark figures. Anyone adopting the approach will still need to measure retrieval quality on their own corpus.
