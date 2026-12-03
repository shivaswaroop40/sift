---
id: 59fdf92964
title: STCLab fixes OpenTelemetry metric errors and finds OBI adds 25% CPU per request
original_title: "Lessons from production: Scaling OpenTelemetry and measuring eBPF overhead"
url: >-
  https://www.cncf.io/blog/2026/12/02/lessons-from-production-scaling-opentelemetry-and-measuring-ebpf-overhead/
source: CNCF
kind: blog
section: infrastructure
date: "2026-12-03"
published_at: "2026-12-02T12:00:00.000Z"
authors:
  - Grace Park
  - Ihyeok Song
  - and Eunseo Park
  - DevOps Engineer
  - STCLab SRE Team
comments: null
tags:
  - opentelemetry
  - ebpf
  - observability
  - cardinality
  - kubernetes
  - tail-sampling
  - blog
why_read: >-
  You get measured eBPF overhead figures, a concrete two-stage Collector design for correct span
  metrics, and a test showing what OBI misses.
rank: 7
interest_score: 6.7
depth_score: 7
novelty_score: 6
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

STCLab's SRE team found their service graph showed 6,801 requests per second for an API that the app SDK put at 26.2. Several gateway Collector replicas wrote the same cumulative counter without a distinguishing label, so rate() read the interleaving as resets. Span metrics were also built after tail sampling, so they reflected kept traces, not served traffic.

They split the gateway into two stages. Spans are routed by trace ID, and metrics are generated before sampling. Each multi-writer series now carries a writer label and queries sum over it. Span metric rates match received spans within 1%. Dropping full object-storage URLs as a dimension cut one service from 58,844 series to about 1,200.

They then measured three eBPF layers. OpenTelemetry eBPF Instrumentation (OBI) raised the C daemon's CPU time per request from 41.6 to 51.8 µs at about 2,400 req/s, a 25% rise. About two-thirds came from header tracking. Sampling did not help, because probes still run on every request. OBI also missed a 13-second freeze that Inspektor Gadget's TCP tracer caught.

In production, Hubble runs everywhere and OBI runs on two low-traffic workloads at about 1% of their CPU limit. The Inspektor Gadget CPU profiler stays out because the daemon lacks symbols and frame pointers. This is one team's measurements on one daemon, so the percentages will not transfer directly.
