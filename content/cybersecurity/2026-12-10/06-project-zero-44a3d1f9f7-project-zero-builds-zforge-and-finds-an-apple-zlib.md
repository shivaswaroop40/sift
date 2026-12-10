---
id: 44a3d1f9f7
title: Project Zero builds ZForge and finds an apple-zlib memory disclosure, CVE-2026-28920
original_title: "Testing ubiquitous binary formats, Part 1: zlib(s)"
url: https://projectzero.google/2026/12/ubiquitous-binary-zlib.html
source: Project Zero
kind: research
section: defence
date: "2026-12-10"
published_at: "2026-12-10T08:00:00.000Z"
authors:
  - Brendon Tiska
comments: null
tags:
  - zlib
  - apple
  - fuzzing
  - cve-2026-28920
  - project-zero
  - memory-disclosure
  - research
why_read: >-
  Read it for the agent-driven method of building format synthesizers and IL fuzzers, and for the
  walk-through of zlib inflate internals leading to the apple-zlib bug.
rank: 6
interest_score: 7.3
depth_score: 8
novelty_score: 7
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

Project Zero describes ZForge, a synthesizer for DEFLATE streams built by LLM agents. It emits syntactically valid but semantically invalid bitstreams, and does not enforce spec limits. For example, it will write CINFO values 0 to 15 although RFC 1950 allows only 0 to 7. A second tool lifts bitstreams into an intermediate language, mutates them and lowers them back.

Using ZForge alongside LLM-assisted audits and a shared test corpus, the author found CVE-2026-28920 in apple-zlib's inflate implementation. It is an uninitialised memory disclosure. The post says it works on Apple devices, including those with Memory Integrity Enforcement. The excerpt does not give the root cause or fix details.

The approach targets a common problem in parser audits. Building an input that reaches a deep branch can take hours and thousands of lines of code. Synthesizers let auditors write tests for a hypothesis quickly, and the IL fuzzer reuses the same corpus. The author plans to apply it to HEVC and AV1 next.

The post notes that upstream zlib has had no memory-safety bug in its default inflate() path since 2005. The finding is in a vendor fork, not upstream. Other forks named include chromium-zlib, cloudflare-zlib, zlib-ng and zlib-rs, which the text does not say are affected.
