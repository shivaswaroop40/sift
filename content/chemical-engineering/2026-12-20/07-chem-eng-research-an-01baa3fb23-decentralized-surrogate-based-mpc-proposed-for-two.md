---
id: 01baa3fb23
title: Decentralized surrogate-based MPC proposed for two-column extractive distillation
original_title: >-
  Decentralized surrogate-based MPC for a two-column extractive distillation system under
  simultaneous disturbances
url: https://www.sciencedirect.com/science/article/pii/S0263876226008804?dgcid=rss_sd_all
source: Chem Eng Research and Design
kind: paper
section: modelling-and-control
date: "2026-12-20"
published_at: null
authors:
  - Angel Santiago Cabezas López
  - Juan Esteban Quintero Arias
  - Manuel Botia
  - Carlos Esteban Ramirez Correa
  - Jorge M. Gómez
comments: null
tags:
  - extractive-distillation
  - mpc
  - process-control
  - surrogate-models
  - disturbance-rejection
  - paper
why_read: >-
  Read the original for the controller structure, the surrogate construction, the disturbance cases,
  and the closed-loop results on the two-column system.
rank: 7
interest_score: 5.7
depth_score: 6
novelty_score: 5
utility_score: 6
scored: true
model: glm-5.3
---

A paper in Chemical Engineering Research and Design proposes a decentralized, surrogate-based model predictive control scheme for a two-column extractive distillation system. The scheme is aimed at operation under simultaneous disturbances, where multiple upsets act together rather than one at a time. Surrogate models stand in for rigorous column models inside the control calculations. Decentralization means separate controllers rather than a single plant-wide optimiser.

Extractive distillation typically pairs an extractive column with a solvent recovery column, and the entrainer circulates between them. An upset in one section propagates into the other. Centralized MPC can handle this coupling but carries a heavy computational load and needs an accurate plant-wide model. Decentralized controllers built on surrogates aim to cut both burdens. Simultaneous disturbances are also the realistic case, since plant upsets rarely arrive alone.

The available source is the title alone. It gives no performance figures, no indication of which disturbances were applied, and no detail on the surrogate construction or loop coordination. Treat the description above as a statement of scope, not of results.
