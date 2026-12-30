---
id: d14bb4de31
title: Kubernetes v1.38 lifts Pod write ceiling from 1,800 to 4,800 QPS by cutting allocations
original_title: "Kubernetes v1.38: Scaling API Server Write Throughput by Cutting Allocations"
url: https://kubernetes.io/blog/2026/12/29/kubernetes-v1-38-api-server-write-throughput/
source: Kubernetes Blog
kind: blog
section: infrastructure
date: "2026-12-30"
published_at: "2026-12-29T18:30:00.000Z"
authors: []
comments: null
tags:
  - kubernetes
  - kube-apiserver
  - garbage-collection
  - write-throughput
  - etcd
  - server-side-apply
  - blog
why_read: >-
  It breaks down where each write-path stage allocates, why bursts degrade stickily, and which KEPs
  delivered the cuts.
rank: 4
interest_score: 7.3
depth_score: 8
novelty_score: 7
utility_score: 7
scored: true
model: glm-5.3
---

Kubernetes v1.38 opens a community-wide push to cut allocations on every API server request path. Since the last release, per-request bytes allocated fell 30% overall, with update and patch down 40% and watch down 73%. Without changing etcd, the healthy write ceiling for Pod objects rose 2.7× from 1,800 to 4,800 QPS, API server CPU at 1,000 QPS fell 54%, and 5,000-node scale tests now carry 4.5 GB of Pod resources, triple the 1.5 GB of v1.37.

The bottleneck in large clusters is not etcd but Go garbage collection in kube-apiserver. Every update decodes, merges, validates and re-encodes the whole object, allocating up to 150 times the object's size, so a small Pod status patch can allocate megabytes. The Go runtime sustains only 6 to 8 GB/s of allocations regardless of core count. Raising GOGC buys temporary headroom at the cost of larger heaps, and extra replicas only delay the limit because each duplicates the watch cache.

A separate hazard sits outside the happy path. Hitting the allocation limit trips fallback paths that allocate more than normal operation, halving throughput and trapping the server in sticky degradation until external client traffic drops by 2× to 3×. The fallbacks include direct etcd lists when the watch cache lags more than 3 seconds behind, conflict retries doing up to ten times the work of a clean write, and forced watcher terminations that push clients into re-lists.

Server-side apply carried the largest cost. Field-management tracking previously accounted for more than half of write-path allocations. Skipping live conversions saved nearly 20% of update allocations, and converting only patched top-level fields in strategic merge patch saved nearly 30% on patch. managedFields strings are now shared across objects through Go string interning, and watch lists under KEP-3157 graduated to GA after beating raw list performance.
