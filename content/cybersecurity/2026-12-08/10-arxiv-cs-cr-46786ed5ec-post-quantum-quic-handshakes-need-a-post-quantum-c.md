---
id: 46786ed5ec
title: Post-quantum QUIC handshakes need a post-quantum ClientHello to stay at one round trip
original_title: "PQC Migration: End-to-End Performance Profiling of Quantum Cryptographic Algorithms in QUIC"
url: https://arxiv.org/abs/2612.10400
source: arXiv cs.CR
kind: paper
section: papers
date: "2026-12-08"
published_at: "2026-12-08T05:00:00.000Z"
authors:
  - Rahul
  - Manjesh K. Hanawal
  - Sameer G. Kulkarni
  - K Tirumaleswar Reddy
comments: null
tags:
  - post-quantum
  - quic
  - tls-1-3
  - ml-dsa
  - merkle-tree-certificates
  - handshake-performance
  - paper
why_read: >-
  Read it for measured handshake latencies and the specific ClientHello and certificate pairings
  that avoid extra round trips when planning post-quantum QUIC deployments.
rank: 10
interest_score: 6.7
depth_score: 7
novelty_score: 6
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

Researchers extended aioquic with FIPS 203 and FIPS 204 algorithms and tested how QUIC's anti-amplification limit (three times the bytes received from an unvalidated client) interacts with post-quantum handshakes. They compared three ClientHello key-share strategies, four certificate-size reductions, and Merkle Tree Certificates. The study covered 672 configurations, four emulated networks and 1.19 million verified handshakes.

Round-trip count followed from flight size against the budget in every case, and the key share sets the budget. A three-certificate ML-DSA-44 chain needs two round trips, 126 ms on LTE against 65 ms for ECDSA. Abridged certificates and Trust Anchor IDs halve the flight but it still overflows the budget.

A landmark-relative Merkle Tree Certificate restores one round trip at 65 ms, but only behind a post-quantum ClientHello, whose second datagram doubles the budget. After an X25519 ClientHello the same certificate stalls. A standalone Merkle Tree Certificate stalls even with an ECDSA key. HelloRetryRequest added a round trip in these measurements and never saved one.
