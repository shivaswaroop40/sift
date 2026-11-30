---
id: 27ccb8ae5b
title: Failover that is rarely used tends to fail, so use it for routine deployments
original_title: If you want failover to work well, use it often
url: https://bencane.com/posts/2026-11-25-failover-often/
source: Hacker News (100+ points)
kind: community
section: infrastructure
date: "2026-11-30"
published_at: "2026-11-29T17:02:54.000Z"
authors:
  - madflojo
comments: https://news.ycombinator.com/item?id=50689816
tags:
  - failover
  - reliability
  - active-active
  - deployments
  - resilience
  - operations
  - community
why_read: >-
  A short, practical argument for turning failover into a deployment step, with a fair caveat about
  what planned shifts do not prove.
rank: 8
interest_score: 6.3
depth_score: 6
novelty_score: 5
utility_score: 8
scored: true
model: claude-sonnet-5-5
---

Benjamin Cane argues that failover only works reliably if you exercise it often. A warm standby can pass health checks while hiding problems. Persistent database connections may go stale without idle timeouts or maximum lifetimes. Firewall rules can change and credentials can expire while the environment sits idle.

Active-active does not remove the risk. Each environment copes with its share of traffic, but a failover can push far more load onto the survivor. Cane says he sees this in teams running three or more environments, which sometimes have to fall back to a single one that cannot take the full volume.

His suggestion is to use failover during releases. Move traffic away from an environment, deploy and validate, then move traffic back. Frequent use gives operators a reason to automate the process. It also forces questions about replication lag, in-flight requests and how long failover actually takes.

He notes a clear limit. A planned traffic shift does not prove that automated failure detection and recovery will work during an unexpected fault. Those mechanisms need separate testing. The post offers no data, only the author's experience.
