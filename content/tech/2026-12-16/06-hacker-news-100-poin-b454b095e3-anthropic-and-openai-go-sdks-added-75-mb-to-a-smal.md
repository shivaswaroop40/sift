---
id: b454b095e3
title: Anthropic and OpenAI Go SDKs added 75 MB to a small project's binary
original_title: The Anthropic and OpenAI SDKs blew up my Go binary size by 75 MB
url: https://jo3-l.dev/posts/chonky-sdk/
source: Hacker News (100+ points)
kind: community
section: languages-and-tools
date: "2026-12-16"
published_at: "2026-12-15T16:19:24.000Z"
authors:
  - jo3_l
comments: https://news.ycombinator.com/item?id=50906767
tags:
  - go
  - binary-size
  - dead-code-elimination
  - reflection
  - llm-sdks
  - community
why_read: >-
  It explains the reflect.MethodByName linker limitation with per-SDK size numbers and shows the
  init-registration pattern that keeps unused code linked.
rank: 6
interest_score: 6.7
depth_score: 7
novelty_score: 6
utility_score: 7
scored: true
model: glm-5.3
---

A developer's small Go project that calls the Anthropic and OpenAI APIs compiled to a binary over 100 MB, with 75 MB traced to the two SDKs. The Anthropic SDK alone needs 2 GB to build. The post works out why Go's dead-code elimination failed to strip code the project never called.

This matters to anyone shipping Go binaries that mix templating with generated API clients. Because html/template uses runtime reflection, passing client values through templates defeated the linker's dead-code elimination, and roughly 500 unused service methods were linked in while one was called. The lesson generalises. Any reflection-heavy dependency can silently disable DCE for every exported method reachable from your types.

Two causes combine. Go's linker disables dead-code elimination for all exported methods when reflect.Value.MethodByName is called with an argument that is not statically known, a documented limitation. Separately, the OpenAI SDK registers union types in package init functions, so variants such as AudioVoiceNewParams stay referenced at runtime even when never used. Removing html/template cut the Anthropic contribution from 25 MB and OpenAI's from 51 MB, but tens of megabytes remained.

The caveats are real. The project only made basic API calls without streaming, and both SDKs are largely generated from API specifications. The author notes that AWS Go SDKs are comparably large yet pull in far less for basic use. The eventual fix was dropping both SDKs for direct HTTP calls, after which the build returned to normal.
