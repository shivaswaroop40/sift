---
id: 9c60338e37
title: Honeycomb cut query costs up to 56% by moving to Lambda Managed Instances
original_title: Inside Honeycomb's Move From Lambda Functions to Managed Instances
url: >-
  https://www.infoq.com/news/2026/12/honeycomb-lambda-functions/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: InfoQ
kind: news
section: infrastructure
date: "2026-12-22"
published_at: "2026-12-22T09:00:00.000Z"
authors:
  - Matt Saunders
comments: null
tags:
  - honeycomb
  - aws-lambda
  - lambda-managed-instances
  - serverless
  - cost-optimisation
  - observability
  - news
why_read: >-
  The original lays out the break-even arithmetic, the utilization traps and the multi-concurrency
  packing behind the savings, in the team's own numbers.
rank: 1
interest_score: 7.7
depth_score: 8
novelty_score: 7
utility_score: 8
scored: true
model: glm-5.3
---

Honeycomb has moved the bulk of its query compute from AWS Lambda Functions to Lambda Managed Instances, which run Lambda execution environments on EC2 capacity the customer selects. Cost per hour of customer data queried fell about 40% in the US and 56% in Europe compared with April, while query volume grew about 30%. Liz Fong-Jones, Technical Fellow at Honeycomb, published the account as Outgrowing Lambda Functions, Not Lambda.

The Functions model stopped fitting on several fronts. Concurrency ramps at about a thousand executions per ten seconds, so queries wanting ten thousand invokes met HTTP 429 responses. GB-second billing charged for time spent waiting on S3, and European CPU sat around 40% busy, so cheaper CPU work did not move the bill. The fleet was also stuck on older Graviton chips, with a per core-millisecond penalty of five to eight times against EC2.

Most savings come from multi-concurrency. Up to 16 invokes run in one execution environment with 4.9 vCPU, so one invoke uses CPU while another waits on S3. Per CPU-second, managed instances on Graviton5 with a Savings Plan are about 7.5 times cheaper than Functions, but the whole fleet is billed whether busy or idle. First fleets averaged 10-16% utilization and net savings started near zero, so the team capped peak execution environments to hold utilization above 20% and added a queue batching up to 64 compatible queries.

The migration took months of performance engineering. One month alone brought more than 150 pull requests on the query path, and Graviton5 tuning alone was worth about 19% less CPU per row. The team also caught a false 60% improvement caused by a change in how decoded bytes were measured, and switched to a metric internal work cannot move, query cost per hour of customer data queried at public list prices. Lambda Functions remains in place for spiky, latency-sensitive work.
