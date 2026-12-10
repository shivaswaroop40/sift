---
id: 98a72b635a
title: HTTP/3 priority handling lets attackers turn race conditions into near-deterministic exploits
original_title: "Orchestrated Chaos: Transforming Stochastic Race Conditions into Deterministic Exploits"
url: https://arxiv.org/abs/2612.14634
source: arXiv cs.CR
kind: paper
section: vulnerabilities
date: "2026-12-10"
published_at: "2026-12-10T05:00:00.000Z"
authors:
  - Efstratios Chatzoglou
  - Vyron Kampourakis
  - Georgios Kambourakis
  - Angelos Stavrou
comments: null
tags:
  - http3
  - race-condition
  - toctou
  - rfc-9218
  - web-security
  - research
  - paper
why_read: >-
  The paper gives the attack mechanics, the measured success rates and a scanning tool, which help
  you judge whether your HTTP/3 services and TOCTOU-prone logic are exposed.
rank: 7
interest_score: 7.3
depth_score: 7
novelty_score: 8
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

A paper describes two attack classes, Temporal Hijacking and Server-Side Race Orchestration, with nine variants in total. They abuse HTTP/3 race conditions and the extensible priorities in RFC 9218. The attacker controls timing through the protocol's internal state, so there is less reliance on network synchronisation. A remote, unprivileged client using standard protocols can exploit time-of-check to time-of-use flaws.

The authors say the method alters the protocol's FIFO state so mutually exclusive actions, such as purchase and cancel, run concurrently. Where single-packet attacks fail, their methods triggered over 16x the permitted transactions in typical N-tier deployments. Padding JSON payloads to induce latency raised success rates a further 20x. Backend databases differed by 67% in resilience.

For defenders, the point is that race conditions may no longer be treated as low-probability bugs. Business logic that relies on request ordering or on a single check before use could be exploited reliably. The authors scanned 10,000 domains and report that 87% of top-ranking web infrastructure is susceptible to priority-based orchestration. These are the authors' figures from an abstract, not independently verified.

The findings were reported to CERT through coordinated disclosure. The authors have released an open-source identification tool, TimeOrch, for finding exposed systems.
