---
id: 820eac4619
title: >-
  Filtered reaction rate model adds intraparticle diffusion and improves coarse-grid gas–solid
  simulations
original_title: Filtered reaction rate model incorporating intraparticle diffusion for reactive gas–solid flows
url: https://aiche.onlinelibrary.wiley.com/doi/10.1002/aic.70643?af=R
source: AIChE Journal
kind: paper
section: modelling-and-control
date: "2026-12-10"
published_at: "2026-12-09T14:27:57.000Z"
authors:
  - Zheqing Huang
  - Yuxuan Zhao
  - Jinxin Ma
  - Qiang Zhou
comments: null
tags:
  - gas-solid-flow
  - two-fluid-model
  - reaction-engineering
  - fluidised-beds
  - effectiveness-factor
  - simulation
  - paper
why_read: >-
  Read the paper for the proposed integrated FRR closure and the ηI threshold, if you rely on
  coarse-grid TFM for reactive fluidised beds with porous catalysts.
rank: 3
interest_score: 6.3
depth_score: 7
novelty_score: 6
utility_score: 6
scored: true
model: claude-sonnet-5-5
---

The paper extends a filtered reaction rate (FRR) model for reactive gas–solid flows by adding the intraparticle diffusion effectiveness factor, ηI. It combines this with the kinetics regime and the external mass transfer regime, using fine-grid two-fluid model (TFM) simulations. The modified Damköhler number still separates the two regimes reliably.

Within the kinetics regime, an FRR model that ignores ηI overestimates the mesoscale effectiveness factor when ηI is below 0.5. Above 0.5 the effect is negligible. The authors link this to a rising Damköhler number as ηI falls, which lowers the mesoscale effectiveness factor.

In coarse-grid TFM tests, the FRR model without intraparticle diffusion gave only modest improvement. The version with ηI agreed much better with filtered fine-grid results. For anyone simulating fluidised bed reactors at industrial scale, porous catalyst particles with strong internal diffusion limits are the case where this correction matters.

This is an abstract, so the validation range is unclear. The comparison is against fine-grid simulations, not experimental data, and the abstract does not say which reaction systems were tested.
