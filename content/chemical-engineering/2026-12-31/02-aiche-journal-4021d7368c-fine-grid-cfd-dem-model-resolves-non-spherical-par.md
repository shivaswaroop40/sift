---
id: 4021d7368c
title: Fine-grid CFD-DEM model resolves non-spherical particle heat transfer and pyrolysis
original_title: >-
  Improved CFD‐DEM modeling of nonsphere‐fluid heat transfer: Method validation and application to a
  pyrolysis reactor
url: https://aiche.onlinelibrary.wiley.com/doi/10.1002/aic.70817?af=R
source: AIChE Journal
kind: paper
section: papers
date: "2026-12-31"
published_at: "2026-12-31T03:57:52.000Z"
authors:
  - Lianyong Zhou
  - Bing Wang
  - Yi Ouyang
  - Xi Gao
  - Yuhao Hu
  - Yongzhi Zhao
comments: null
tags:
  - cfd-dem
  - heat-transfer
  - pyrolysis
  - non-spherical-particles
  - spouted-bed
  - paper
why_read: >-
  The original gives the model formulation, its validation cases, and the spouted-bed pyrolysis
  results showing how particle shape affects conversion.
rank: 2
interest_score: 6.3
depth_score: 7
novelty_score: 6
utility_score: 6
scored: true
model: glm-5.3
---

Researchers report a fine-grid unresolved CFD-DEM framework for non-spherical particles with coupled heat transfer and thermochemical conversion. The method adds particle-scale fluid temperature reconstruction and conservative redistribution of interphase heat sources. This keeps particle-fluid heat exchange accurate and numerically stable when the grid approaches or falls below particle size. Validation covers forced convection around a fixed cylinder and transient heating in packed and fluidized beds.

The team then applies the model to a spouted-bed biomass pyrolysis reactor. Particle morphology regulates reactor performance through coupled effects on particle motion, thermal response and reaction intensity. For engineers designing or scaling gas-solid reactors, this offers a way to quantify how particle shape, not just size, drives conversion behaviour.

The practical gain is stability. Standard unresolved CFD-DEM struggles once grid cells shrink to particle scale, which is exactly where accurate heat transfer resolution is wanted. The conservative redistribution of interphase heat sources is what prevents that breakdown under fine-grid conditions.
