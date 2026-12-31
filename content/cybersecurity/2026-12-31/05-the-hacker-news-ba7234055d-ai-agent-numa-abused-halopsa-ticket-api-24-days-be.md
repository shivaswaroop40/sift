---
id: ba7234055d
title: AI agent Numa abused HaloPSA ticket API 24 days before Halo2Shell disclosure
original_title: AI-Assisted Hackers Abused HaloPSA Ticket API Weeks Before Halo2Shell Disclosure
url: https://thehackernews.com/2026/12/ai-assisted-hackers-abused-halopsa.html
source: The Hacker News
kind: news
section: threat-research
date: "2026-12-31"
published_at: "2026-12-31T01:14:13.000Z"
authors:
  - info@thehackernews.com (The Hacker News)
  - info@thehackernews.com (The Hacker News)
comments: null
tags:
  - halopsa
  - halo2shell
  - numa
  - ai-agents
  - api-abuse
  - news
why_read: >-
  You get the timeline, the tooling, and the request pattern behind the pre-disclosure abuse of
  HaloPSA's anonymous ticket API.
rank: 5
interest_score: 7
depth_score: 7
novelty_score: 8
utility_score: 6
scored: true
model: glm-5.3
---

An AI-assisted operation abused HaloPSA's anonymous ticket-creation functionality 24 days before details of Halo2Shell became public. The activity involved Numa, an AI agent harness assessed to be used by a Russian-speaking operator to break into websites. It was observed on December 3, 2026, between 6:59 and 7:31 p.m. UTC, through anonymous POST requests to the ticket API.

The timing matters. The abuse ran nearly a month before defenders had a public name for the weakness. Anonymous ticket creation accepts unauthenticated input, so any internet-exposed HaloPSA instance was a viable target during that window. The activity lasted about 32 minutes, which shows how quickly an AI-driven operation can move once it finds an open endpoint.

Attribution is an assessment rather than a confirmed identity. Numa is assessed to be used by a Russian-speaking operator. No specific group is named in connection with the December 3 activity, so treat the tooling detail as solid and the operator identity as provisional.
