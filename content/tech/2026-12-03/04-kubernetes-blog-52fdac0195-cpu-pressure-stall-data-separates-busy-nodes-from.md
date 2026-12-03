---
id: 52fdac0195
title: CPU pressure stall data separates busy nodes from contended ones where kubectl top cannot
original_title: "Beyond CPU Utilization: Using PSI to Diagnose Kubernetes Resource Contention"
url: https://kubernetes.io/blog/2026/12/01/using-psi-to-diagnose-kubernetes-resource-contention/
source: Kubernetes Blog
kind: blog
section: infrastructure
date: "2026-12-03"
published_at: "2026-12-01T18:00:00.000Z"
authors: []
comments: null
tags:
  - kubernetes
  - psi
  - cpu-throttling
  - observability
  - kubelet
  - performance
  - blog
why_read: >-
  You get the exact commands, metric names and a three-case reading guide for telling contention
  from CFS throttling, plus a kind-based setup to reproduce it.
rank: 4
interest_score: 7
depth_score: 7
novelty_score: 6
utility_score: 8
scored: true
model: claude-sonnet-5-5
---

A Kubernetes blog post tests Linux Pressure Stall Information (PSI) on a kind node limited to two CPUs. With two busy loops and with six, kubectl top showed 2001m both times. Node CPU pressure (some.avg10) was 0.33% in the first run and 99.63% in the second. PSI metrics are stable in Kubernetes v1.36.

A third run used one pod with two loops and a 500m CPU limit. The node used about 0.51 of its two CPUs, yet pressure averaged 75.23%. The container's CFS throttled-periods counter read 1905. The pod was held back by its own limit, so adding node capacity would not have helped.

Per-pod figures show the same gap. In the six-loop run, three pods used 616m to 708m each, which looks like modest demand. Their PSI readings were 69%, 99.73% and 99.79%. The kubelet Summary API exposes PSI per node, pod and container, and cadvisor exports container_pressure_cpu_waiting_seconds_total for Prometheus.
