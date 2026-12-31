---
id: 05cee34eb4
title: Lambda adopts Nvidia's co-packaged optics and measures up to 10.1 percent lower latency
original_title: "Less power, less complexity, less latency: Lambda sings praise for CPO switching"
url: >-
  https://www.theregister.com/networks/2026/12/30/less-power-less-complexity-less-latency-lambda-sings-praise-for-cpo-switching/5318365
source: The Register
kind: news
section: infrastructure
date: "2026-12-31"
published_at: "2026-12-30T13:11:00.000Z"
authors:
  - Tobias Mann
comments: null
tags:
  - cpo
  - silicon-photonics
  - nvidia
  - lambda
  - neocloud
  - networking
  - news
why_read: >-
  Nvidia and Lambda give the concrete power, latency and reliability numbers behind co-packaged
  optics, plus the caveats.
rank: 8
interest_score: 6.3
depth_score: 6
novelty_score: 7
utility_score: 6
scored: true
model: glm-5.3
---

Lambda, one of the first major neoclouds to adopt co-packaged optics, has been running Nvidia's Quantum-X CPO switches in its data centres since earlier this year. CPO moves the optical transceivers into the switch ASIC package, replacing front-panel pluggables with direct MPO fibre connectors. Nvidia claims up to 3.5x better power efficiency; a single 800 Gbps pluggable can draw 30 watts, or 4.3 kW across a 115.2 Tbps switch.

The power saving converts straight into compute. Nvidia's Gilad Shainer says each switch moved from pluggable to CPO frees about half a GPU's worth of power, worth more than $100k over three years, assuming a gigawatt data centre with 400,000 GPUs generates $40 billion a year. Lambda's product engineering head Dave Ward adds that fewer components made deployment faster, and that latency fell 3.8 percent at small scale and 10.1 percent at larger clusters.

The trade-off is blast radius. A failed pluggable loses one port; a failed CPO optical engine can take out dozens or all of them. Nvidia claims CPO mean time between failures matches a pluggable switch without transceivers, but Ward concedes the switches have not been in the field long enough to prove it. Quantum-X runs in hybrid mode, so Lambda can mix CPO and pluggable switches under the same tooling if supply tightens. Broadcom's CPO ASICs, already commercialised by Celestica, offer an alternative.
