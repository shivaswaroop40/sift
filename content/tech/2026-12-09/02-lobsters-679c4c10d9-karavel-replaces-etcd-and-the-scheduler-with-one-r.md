---
id: 679c4c10d9
title: Karavel replaces etcd and the scheduler with one Rust process to scale Kubernetes pod scheduling
original_title: Solving the k8s-1m Problem
url: https://kyle.cascade.family/posts/solving-the-k8s-1m-problem/
source: Lobsters
kind: community
section: infrastructure
date: "2026-12-09"
published_at: "2026-12-09T17:19:05.000Z"
authors:
  - kyle.cascade.family via doublej472
  - kyle.cascade.family via doublej472
comments: https://lobste.rs/s/qvrmpd/solving_k8s_1m_problem
tags:
  - kubernetes
  - scheduler
  - etcd
  - rust
  - performance
  - hpc
  - community
why_read: >-
  You get the specific storage and scheduling choices that remove etcd and Go GC as bottlenecks, and
  the argument for scoping the shortcut to three object kinds.
rank: 2
interest_score: 7.3
depth_score: 7
novelty_score: 7
utility_score: 8
scored: true
model: claude-sonnet-5-5
---

Kyle Cascade describes Karavel, an experiment that collapses etcd, the scheduler, the kubelet-facing API and the node lifecycle controller into a single Rust process. The stock kube-apiserver stays in front and talks to it over a Unix socket that speaks the etcd v3 protocol. Stock kubelets connect through a thin gateway served from memory.

The design holds all objects in one memory arena in native protobuf form. Lease heartbeats are not written, since 1M nodes at a 10 s interval would mean 100k writes a second. Only unreachable and recovered transitions are logged. Writes are batched, up to 4096 per synced RocksDB write. The scheduler runs over a columnar index. The author claims this is 50 to 300 times upstream scheduler_perf thresholds.

Only Pod, Node and Lease take the fast path. Everything else, including CRDs, is stored as opaque bytes behind the normal API server. Raft replication between control nodes still provides HA. The author argues this keeps the middle ground of the Borg, Omega and Kubernetes paper, with a special-purpose store behind a general API.

The source text is truncated, and the numbers come from the author's own claims. Compatibility is argued from the Kubernetes test suite and the use of unmodified components, with the caveat of 'almost' everything. The 60 pods per second figure is a 2016 CoreOS measurement on a 100-node cluster, so it is a dated baseline.
