---
id: c79680726d
title: CFD-PBM moment method reproduces K2SO4 crystallization in withheld experiments
original_title: >-
  Development and experimental validation of CFD–PBM simulation for cooling crystallization using
  quadrature‐based moment methods
url: https://aiche.onlinelibrary.wiley.com/doi/10.1002/aic.70777?af=R
source: AIChE Journal
kind: paper
section: modelling-and-control
date: "2026-12-13"
published_at: "2026-12-11T02:50:29.000Z"
authors:
  - Junjie Li
  - Shirun Qiu
  - Bo Kong
comments: null
tags:
  - crystallization
  - population-balance
  - cfd
  - agglomeration
  - moment-methods
  - k2so4
  - paper
why_read: >-
  The full paper gives the QBMM solver formulation, the Taylor-Couette benchmark setup, and the
  calibration and screening procedure used to compare the two agglomeration closures.
rank: 8
interest_score: 6
depth_score: 7
novelty_score: 5
utility_score: 6
scored: true
model: glm-5.3
---

The paper builds a CFD-PBM solver for cooling crystallization using quadrature-based moment methods, coupling heat and solute transport with nucleation, growth and agglomeration. The coupled transport-population implementation is checked against a Taylor-Couette literature benchmark with published kinetics. The solver is then applied to eight K2SO4 experiments covering different cooling rates, seeding conditions and agitation speeds of 250 and 350 rpm.

Under a common Saffman-Turner collision frequency and consistent observation and scoring procedures, the authors calibrated Hounslow and Ilievski agglomeration closures independently. Ilievski gave the lower preliminary calibration error, so that closure was refined further by multiobjective optimization. On two experiments withheld from that optimization, the locked parameters reproduced the principal evolution of Sauter mean diameter, normalized particle number and crystal size distribution, with reporting scores of 0.507 and 0.389.

Agglomeration is often the weakest part of a crystallizer model, and this framework gives a repeatable route for screening and refining candidate closures against measured data. For engineers modelling seeded or agitated cooling crystallization, it shows how far one calibrated closure can be pushed across cooling rates, seeding states and stirrer speeds before it fails.

The agreement is partial rather than exact. The abstract does not define the reporting score scale, so the absolute quality behind 0.507 and 0.389 is hard to judge. The closure comparison also rests on a single Saffman-Turner collision frequency, so the ranking may not hold under different hydrodynamic assumptions.
