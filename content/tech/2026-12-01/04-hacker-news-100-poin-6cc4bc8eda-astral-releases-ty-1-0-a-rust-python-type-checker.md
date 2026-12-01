---
id: 6cc4bc8eda
title: Astral releases ty 1.0, a Rust Python type checker it calls production-ready
original_title: "Ty 1.0: Fast Python type checker and language server"
url: https://astral.sh/blog/ty-1.0
source: Hacker News (100+ points)
kind: community
section: languages-and-tools
date: "2026-12-01"
published_at: "2026-12-01T16:55:20.000Z"
authors:
  - burntsushi
comments: https://news.ycombinator.com/item?id=50717444
tags:
  - python
  - type-checking
  - rust
  - astral
  - developer-tooling
  - language-server
  - community
why_read: >-
  The original has the full benchmark charts, the generics and Pydantic examples that show where ty
  differs from mypy, Pyright and Pyrefly, and the adoption audit method.
rank: 4
interest_score: 7
depth_score: 6
novelty_score: 7
utility_score: 8
scored: true
model: claude-sonnet-5-5
---

Astral has released ty 1.0, a Python type checker and language server written in Rust. It says ty is now the default type checker at OpenAI, covering millions of lines of Python. Astral reports a median 24x speedup and 73% lower peak memory use from that internal migration.

In Astral's own benchmarks on an M3 Max, ty was fastest on 16 of 18 projects. It was 1.46x faster than Pyrefly and 3.56x faster than Zuban by geometric mean. For editor updates it was fastest on 14 of 17 projects, 7.73x faster than Pyrefly.

Accuracy on the Python typing conformance suite improved from 224 false positives and 405 false negatives at Beta to 14 and 13. Astral gives mypy's figures as 190 and 109, but calls the suite an imperfect proxy. 1.0 adds a new generics solver, bidirectional inference, and built-in support for Pydantic, Django, pytest and attrs.

Adoption figures come with caveats. In an audit of the 25,000 most-downloaded PyPI packages, 11.6% of repositories with a type checker used ty, third behind mypy and Pyright. Among repositories created in the last year, ty had 22.6%, against 26.0% for Pyright and 62.9% for mypy.
