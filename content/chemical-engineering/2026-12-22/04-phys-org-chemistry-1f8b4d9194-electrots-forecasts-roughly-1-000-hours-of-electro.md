---
id: 1f8b4d9194
title: ElectroTS forecasts roughly 1,000 hours of electrolyzer wear from the first 100 hours
original_title: First 100 hours of operation help AI predict long-term wear in electrolyzers
url: https://phys.org/news/2026-12-hours-ai-term-electrolyzers.html
source: Phys.org Chemistry
kind: news
section: papers
date: "2026-12-22"
published_at: "2026-12-21T21:30:02.000Z"
authors: []
comments: null
tags:
  - electrolyzers
  - degradation
  - machine-learning
  - forecasting
  - transfer-learning
  - electrochemistry
  - news
why_read: >-
  The JACS paper gives the full method, the 25,000-hour dataset and the transfer-learning results
  for solid-oxide CO2 electrolysis.
rank: 4
interest_score: 6
depth_score: 5
novelty_score: 7
utility_score: 6
scored: true
model: glm-5.3
---

Researchers at EPFL have built a machine-learning model, ElectroTS, that predicts electrolyzer degradation from early operating data. Trained on more than 25,000 hours of voltage measurements from water electrolyzers run with different materials and operating conditions, the model uses the first 100 hours of operation to forecast performance over roughly 1,000 hours. It outperformed several statistical and machine-learning baselines on devices excluded from its training data.

The result matters because durability testing is slow and expensive. Electrolyzers must run for thousands of hours to assess ageing, and voltage fluctuates with fluid flow and gas bubbles, so normal variation is hard to separate from lasting deterioration. ElectroTS learns both gradual changes and short-term fluctuations, and combines forecasts with confidence intervals to estimate when a device will cross a predefined degradation threshold.

The team also adapted the model to solid-oxide cells that convert carbon dioxide into carbon monoxide. Transfer learning with a small amount of data from these devices roughly halved prediction errors compared with training a new model from scratch, which suggests different electrolysis technologies share patterns of deterioration. The claim that manufacturers could predict tens of thousands of hours in real environments remains a stated goal rather than a demonstrated result.
