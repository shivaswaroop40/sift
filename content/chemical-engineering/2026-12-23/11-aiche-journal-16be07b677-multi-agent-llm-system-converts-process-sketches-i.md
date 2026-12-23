---
id: 16be07b677
title: Multi-agent LLM system converts process sketches into Aspen HYSYS flowsheets
original_title: "Sketch2Simulation: Automating flowsheet generation via multi‐agent large language models"
url: https://aiche.onlinelibrary.wiley.com/doi/10.1002/aic.70739?af=R
source: AIChE Journal
kind: paper
section: modelling-and-control
date: "2026-12-23"
published_at: "2026-12-23T02:34:59.000Z"
authors:
  - Abdullah Bahamdan
  - Emma Pajak
  - Kalpesh M. Patel
  - Rohit S. Patwardhan
  - John D. Hedengren
  - Antonio del Rio‐Chanona
comments: null
tags:
  - llm
  - flowsheet
  - aspen-hysys
  - process-simulation
  - automation
  - paper
why_read: >-
  You will get the three-layer architecture, the four case study results, and the ablation findings
  that show where the approach still fails.
rank: 11
interest_score: 5.7
depth_score: 5
novelty_score: 7
utility_score: 5
scored: true
model: glm-5.3
---

A paper in AIChE Journal presents a multi-agent large language model system that turns process diagrams into Aspen HYSYS flowsheet topologies. Diagrams pass through an intermediate representation before becoming simulator topologies. The work splits the task across three layers, covering diagram parsing, simulation model synthesis, and workflow diagnostics with recovery. Tested on four case studies of increasing complexity, the system built valid topologies in every case, with complete structural fidelity on the simpler ones.

Converting sketches into executable simulation models is a manual bottleneck in process systems engineering. It demands simulator-specific expertise that many teams lack. This work points to a route for automating that front-end modelling effort. The layered design also localises errors explicitly and reduces hallucination risk, which matters when language model output feeds an engineering tool. Ablation analysis indicates each architectural component contributes to overall performance.

The authors flag clear limits. Dense diagram structures, implicit diagram semantics, and simulator-interface constraints remain difficult. The evaluation rests on four case studies rather than industrial-scale flowsheets, so plant-sized performance is untested. Structural fidelity also drops from complete on simple cases to high on complex ones.
