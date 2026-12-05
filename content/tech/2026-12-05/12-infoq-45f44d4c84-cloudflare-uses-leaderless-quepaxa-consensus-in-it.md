---
id: 45f44d4c84
title: Cloudflare uses leaderless QuePaxa consensus in its experimental Meerkat service
original_title: Cloudflare Adopts QuePaxa, a Leaderless Consensus Algorithm
url: >-
  https://www.infoq.com/news/2026/12/quepaxa-consensus-algorithm/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: InfoQ
kind: news
section: systems
date: "2026-12-05"
published_at: "2026-12-05T05:42:00.000Z"
authors:
  - Renato Losio
comments: null
tags:
  - consensus
  - distributed-systems
  - cloudflare
  - quepaxa
  - fault-tolerance
  - paxos
  - news
why_read: >-
  The Cloudflare post should explain why the team chose QuePaxa over Raft for wide-area use, and how
  the four-phase design behaves when a leader degrades.
rank: 12
interest_score: 6.3
depth_score: 6
novelty_score: 7
utility_score: 6
scored: true
model: claude-sonnet-5-5
---

Cloudflare has adopted QuePaxa, a consensus algorithm that makes progress without a stable leader, in Meerkat, an experimental consensus service for coordinating geographically distributed infrastructure. Any node can propose a value. A short, configurable timeout lets other nodes take over without first detecting that a leader has failed. Each round has four phases, and proposers advance after hearing from a majority of recorders.

Cloudflare's engineers say Raft, Multi-Paxos and Viewstamped Replication often suffer on wide-area networks with volatile connectivity and latency. In their own tests, with servers on nearly every continent, Meerkat kept processing requests when the leader crashed, disconnected or slowed. They say they have never seen it stall completely.

For anyone running consensus across regions, the interesting point is the failure mode. One commenter notes that a wrong guess about failure then costs throughput rather than availability, with the system falling back from one round trip to three. Slow and dead nodes are hard to tell apart on the internet, and leader election logic can become the outage.

The evidence is thin. It is Cloudflare's description of its own experimental system, with no published figures in this report. The underlying research paper is on ACM. Some Reddit users asked how multiple proposers are kept from conflicting, and the article does not answer that.
