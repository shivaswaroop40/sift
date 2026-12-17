---
id: fdd54c7e8b
title: Cloudflare runs 40 million Git repositories on Durable Objects and SQLite
original_title: "Scaling Git for Agents: Inside Cloudflare’s 40 Million Repository Architecture"
url: >-
  https://www.infoq.com/news/2026/12/cloudflare-git/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: InfoQ
kind: news
section: systems
date: "2026-12-17"
published_at: "2026-12-16T07:00:00.000Z"
authors:
  - Matt Foster
comments: null
tags:
  - git
  - cloudflare
  - sqlite
  - durable-objects
  - scalability
  - news
why_read: >-
  The original details the storage layout and push and clone mechanics behind Cloudflare's Git
  engine, and compares it with Netlify's and GitHub's approaches.
rank: 10
interest_score: 6.7
depth_score: 7
novelty_score: 7
utility_score: 6
scored: true
model: glm-5.3
---

Cloudflare has scaled Artifacts, its Git hosting service, past 40 million repositories after a fivefold increase in 90 days. It now handles about 1.5 billion operations a month. The median repository is 120 KB, with over 500,000 repositories created and 60,000 forks daily. Each repository runs in its own Durable Object with an embedded SQLite database, so inactive repositories keep their data without compute charges and competing writes are coordinated inside the repository, with no separate locking service.

The growth comes from platforms and coding agents that create small, short-lived repositories per project, session or task. That workload brings a second access pattern too. Applications want to read files, directory trees and commits without cloning. Cloudflare stores compressed Git objects alongside SQL tables for commits and history, and reports direct reads above 30 million operations a day. Pushes are decompressed and verified incrementally from the packfile before batch writes to SQLite, and clones stream objects straight from the database at the rate the client consumes them.

The replacement engine was rolled out across tens of millions of repositories without migrating data. Others face the same pressure differently. Netlify reported a fourteenfold rise in projects arriving without an existing Git host, and runs conventional Git against disposable local caches backed by S3, using conditional writes on branch references to stop competing writers overwriting each other. GitHub's Project Rubicon separates immutable objects in Azure Blob Storage from mutable reference states, and reached 7,200 pushes per second on a single repository in internal testing.
