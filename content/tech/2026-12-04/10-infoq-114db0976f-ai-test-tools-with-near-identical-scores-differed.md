---
id: 114db0976f
title: AI test tools with near-identical scores differed on false passes in a 50-scenario benchmark
original_title: "Article: Beyond Pass Rate: Scoring AI Test Automation on Reliability, Perception, and Intent"
url: >-
  https://www.infoq.com/articles/scoring-ai-test-automation/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: InfoQ
kind: news
section: ai-and-ml
date: "2026-12-04"
published_at: "2026-12-03T09:00:00.000Z"
authors:
  - Amanul Chowdhury
comments: null
tags:
  - ai-testing
  - test-automation
  - playwright
  - benchmarks
  - false-positives
  - quality-engineering
  - news
why_read: >-
  The original gives the scoring equations, the false-heal and intent-violation counts per tool, and
  the method for checking a verdict against the application's own record.
rank: 10
interest_score: 6
depth_score: 6
novelty_score: 6
utility_score: 6
scored: true
model: claude-sonnet-5-5
---

PRISM is a benchmark for end-to-end web testing, built by the article's author. It scores tools on reliability (acting when the page is ready), semantic synchronisation (engaging the correct control) and intent alignment (verdict matches outcome). The Q4 2026 round covered seven systems across 50 scenarios, with six runs each. Kane and Momentic scored 0.767 and 0.765, yet Kane gave a false pass in nine scenarios and Momentic in five.

Intent alignment had the lowest mean score for every system. Hercules, an open-source agent, had 26 false-heal scenarios, and Playwright, the scripted baseline, had eight. All six AI systems matched or beat Playwright on mean reliability, though Hercules was nearly tied with it. No AI entry beat the baseline on perception in the Lying DOM category.

The author multiplies the three scores per run, so a correct click followed by a wrong verdict scores zero. Averaging the dimensions first would lose that link. Kane's mean scores multiply to 0.599, but its run-level index is 0.767.

Caveats apply. The author created the benchmark and coauthored the earlier scoring method. Kane and Momentic were configured by their vendors, while the other five were configured by the author's team from public documentation.
