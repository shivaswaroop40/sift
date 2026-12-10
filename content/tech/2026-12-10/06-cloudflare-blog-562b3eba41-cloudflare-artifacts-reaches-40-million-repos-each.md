---
id: 562b3eba41
title: Cloudflare Artifacts reaches 40 million repos, each backed by its own Durable Object
original_title: What we learned from scaling Git to 40 million repos in 3 months
url: https://blog.cloudflare.com/scaling-artifacts-to-40-million-repos/
source: Cloudflare Blog
kind: blog
section: infrastructure
date: "2026-12-10"
published_at: "2026-12-10T14:02:57.000Z"
authors:
  - Dina Kozlov
comments: null
tags:
  - git
  - cloudflare
  - durable-objects
  - sqlite
  - ai-agents
  - scaling
  - blog
why_read: >-
  Read it for the Durable Object and SQLite design behind per-repo isolation and streaming pushes,
  and for the Zig to TypeScript engine rewrite the excerpt cuts off before explaining.
rank: 6
interest_score: 7.3
depth_score: 7
novelty_score: 8
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

Cloudflare says Artifacts, its Git hosting service, grew about 5x in 90 days to more than 40 million repositories. It sees over 500,000 repos created daily, peaking at 750,000, and about 1.5 billion operations a month. The median repo is around 120 KB. Artifacts is now generally available, including on the free tier.

Each repo is a Durable Object with its own embedded SQLite database. Raw compressed Git objects sit beside SQL tables for commits and trees. Single-threaded writes mean concurrent pushes to a branch are serialised, so one succeeds and one is rejected, with no separate lock service. Idle repos cost only storage.

Usage differs from the monorepo pattern. Direct API reads such as readFile and readTree have grown over 200x since early September to over 30 million a day at about 42 ms p50. Cloudflare says more accounts now use them than git pull. Repo-scoped short-lived tokens are minted in the hundreds of millions monthly.

Large pushes are streamed into SQLite as hidden rows and made visible once verified, rather than buffered in memory. The text is truncated at a rewrite of the Git engine from Zig to TypeScript, so the reasons and results are not covered here. All figures are Cloudflare's own.
