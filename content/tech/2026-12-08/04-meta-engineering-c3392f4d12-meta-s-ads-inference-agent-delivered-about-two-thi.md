---
id: c3392f4d12
title: Meta's ads inference agent delivered about two-thirds of a capacity target in four months
original_title: "From Domain Expertise to AI Agents: Scaling Ads Inference Fleet Optimization at Meta"
url: >-
  https://engineering.fb.com/2026/12/07/ml-applications/from-domain-expertise-to-ai-agents-scaling-ads-inference-fleet-optimization-at-meta/
source: Meta Engineering
kind: blog
section: ai-and-ml
date: "2026-12-08"
published_at: "2026-12-07T17:00:57.000Z"
authors: []
comments: null
tags:
  - ai-agents
  - inference
  - capacity-planning
  - autoscaling
  - meta
  - fleet-optimization
  - blog
why_read: >-
  You get a concrete account of how a large operator structures agents around capacity tuning, and
  why validation rather than discovery limits the gains.
rank: 4
interest_score: 7
depth_score: 7
novelty_score: 7
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

Meta has built the Ads Serving Efficiency Agent (ASEA), an orchestration agent that coordinates subagents tuning its ads inference fleet. Subagents cover autoscaling, load balancing, retiring unused deployments, traffic routing, container sizing, capacity estimation and deployment topology. In four months, Meta says ASEA contributed to about two-thirds of the capacity efficiency target for the ads inference service. One team launched a model with twice the compute per request on roughly the same footprint.

The agents read from a shared data layer and apply domain skills that encode engineers' decision rules, exclusions and safety guardrails. They draft changes and gather evidence. Engineers review every proposal and monitor every rollout. Existing scripts still run the load tests, telemetry queries and health checks. The agents interpret the results, for example by noting that low compute use does not justify cuts if memory bandwidth is the real limit.

Meta's main lesson is that agents find efficiencies faster than the team can prove them safe. Validation, not discovery, is now the bottleneck. The post argues the task suits agents because it is read-heavy, pattern-driven and verifiable against deployment size, system health and reclaimed capacity. The excerpt is truncated, so detail on the validation process is missing. The two-thirds figure is Meta's own and is not independently checked.
