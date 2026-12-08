---
id: 8b90707bf9
title: Researchers find residential proxy exits at about 80% of a research network's institutions
original_title: "Exit Signs: a Deep Dive into the Backhaul Infrastructure of User-Installed Residential Proxies"
url: https://arxiv.org/abs/2612.07426
source: Lobsters
kind: community
section: security
date: "2026-12-08"
published_at: "2026-12-07T21:41:47.000Z"
authors:
  - arxiv.org via fanf
  - arxiv.org via fanf
comments: https://lobste.rs/s/9m3mpu/exit_signs_deep_dive_into_backhaul
tags:
  - residential-proxies
  - network-security
  - netflow
  - abuse-detection
  - education-networks
  - research
  - community
why_read: >-
  The paper describes how the backhaul servers were enumerated and fingerprinted through
  certificates, and how the list works on flow data, which is useful if you run a network that could
  carry this traffic.
rank: 7
interest_score: 6.7
depth_score: 7
novelty_score: 7
utility_score: 6
scored: true
model: claude-sonnet-5-5
---

Khan and colleagues reverse engineered the exit software of 17 residential proxy providers to see how exits reach the backhaul servers that carry customer traffic. Ten providers assign backhaul servers on request, five of those only to authenticated clients, and ten split backhaul by region. Over eight months the team found 3,900 unique backhaul IP addresses.

They built a rolling, provider-specific list from these addresses and applied it to flow data from a large national research and education network. It found exits at about 80% of connected institutional customers. Traffic followed weekly and term-time patterns, which the authors read as exits sitting mostly on personal devices on campuses.

The team and the network notified 72 institutions, and 47 responded. Some exits came bundled with third-party software or spread through synchronised browser profiles, so the user had not knowingly installed them. The authors say this undermines providers' claims that they source exits ethically.
