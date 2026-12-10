---
id: 095ef93c68
title: GitHub's November incidents trace to new Azure limits, as 46 of 51 MySQL primaries move
original_title: "GitHub availability report: November 2026"
url: https://blog.github.com/news-insights/company-news/github-availability-report-november-2026/
source: GitHub Blog
kind: blog
section: infrastructure
date: "2026-12-10"
published_at: "2026-12-10T01:36:41.000Z"
authors:
  - Jakub Oleksy
comments: null
tags:
  - github
  - azure
  - incident-report
  - mysql
  - rate-limiting
  - migration
  - blog
why_read: >-
  The post-incident write-ups give a concrete account of how rate-limit scope changes and retry
  behaviour caused failures during a live cross-region database migration.
rank: 2
interest_score: 7.7
depth_score: 8
novelty_score: 8
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

GitHub reported five incidents in November and detailed two. On 9 November, a staged move of a core Actions database to a new region sent traffic past rate limits that were set too low. At the worst point 65% of workflow runs were affected, and some runs kept holding concurrency groups afterwards.

Services retried rate-limited requests without treating them as failures, so they did not back off. The retries added load to a region already over its limits. GitHub shifted part of the traffic back, then raised limits and capacity. It says it is adding capacity checks to migrations and backoff on this error class.

On 10 November, a change made a background job run far more often than needed. Repository servers overloaded at peak, slowing pull request pages and Git fetches. About 7% of workflow events were delayed at worst, and a few needed re-triggering. GitHub fixed the job and paused non-urgent jobs.

The migration is well advanced. After a 5 December weekend move of six coupled databases, 46 of 51 MySQL primaries run in Azure. Central US serves roughly 90% of core requests, and East US 3 took its first traffic at about 1%. GitHub also reports load shedding and a 4 minute 40 second recovery drill.
