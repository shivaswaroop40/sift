---
id: 1cf8157b9e
title: MetalBear's rammux moved 4.7 GiB, twice hyper's HTTP/2, under the same memory limit
original_title: "rammux: Why We Wrote Our Own TCP Multiplexer"
url: https://metalbear.com/blog/rammux/
source: Lobsters
kind: community
section: systems
date: "2026-12-22"
published_at: "2026-12-22T04:54:52.000Z"
authors:
  - metalbear.com by aviram
  - metalbear.com by aviram
comments: https://lobste.rs/s/b5710m/rammux_why_we_wrote_our_own_tcp
tags:
  - tcp-multiplexing
  - flow-control
  - http2
  - kubernetes
  - mirrord
  - community
why_read: >-
  The post details rammux's design, the failure modes of shared-buffer and fixed-window
  multiplexers, and how the benchmark was run.
rank: 12
interest_score: 6
depth_score: 7
novelty_score: 6
utility_score: 5
scored: true
model: glm-5.3
---

MetalBear is shipping version 2 of the mirrord protocol with rammux, a TCP multiplexer it wrote itself, instead of the usual gRPC over HTTP/2. In one benchmark, built by the authors to compare mainstream multiplexers, rammux moved 4.7 GiB of data between two Google Cloud regions under the same memory limit. hyper's HTTP/2 managed 2.2 GiB with its adaptive window and 1.9 GiB with raised fixed windows. yamux moved 2.7 GiB.

mirrord runs a local process as if it were inside a Kubernetes cluster, relaying traffic, files and environment variables through a target pod. The CLI reaches the cluster via the Kubernetes API server, the same path as kubectl port-forward, which forwards byte streams only, so QUIC is not an option. One session carries dozens of flows over a single TCP connection, so a slow reader on one flow must not stall the rest, and in-cluster memory needs a hard limit.

The post explains why existing designs fell short. Framing with one shared buffer and no per-stream flow control can deadlock the connection when a reply sits behind data nobody reads; smux v1, still negotiated by AWS Session Manager for port forwarding, works this way. Fixed per-stream windows cap a stream at window divided by round trip time, so 1 MiB over a 250 ms round trip gives 34 Mbit/s.
