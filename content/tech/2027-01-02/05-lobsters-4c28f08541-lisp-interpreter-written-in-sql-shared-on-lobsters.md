---
id: 4c28f08541
title: Lisp interpreter written in SQL shared on Lobsters
original_title: Lisp interpreter in SQL
url: https://explainextended.com/2025/12/31/happy-new-year-17/
source: Lobsters
kind: community
section: languages-and-tools
date: "2027-01-02"
published_at: "2027-01-01T18:54:41.000Z"
authors:
  - explainextended.com via squadette
  - explainextended.com via squadette
comments: https://lobste.rs/s/zautck/lisp_interpreter_sql
tags:
  - lisp
  - sql
  - interpreters
  - databases
  - community
why_read: >-
  You will find the original write-up of a Lisp interpreter implemented in SQL, plus the Lobsters
  discussion.
rank: 5
interest_score: 5
depth_score: 6
novelty_score: 6
utility_score: 3
scored: true
model: glm-5.3
---

A post titled "Lisp interpreter in SQL" was shared on Lobsters, linking to explainextended.com. The URL dates it to 31 December 2025 and carries the slug "happy-new-year-17", which suggests the seventeenth entry in an annual New Year series on that site. The captured source contains only the link and a comments marker, so no implementation details or discussion text came through.

The draw for practitioners is the mechanism. Interpreters in SQL normally rest on recursive common table expressions, which engines run as fixed-point iteration with strict limits on aggregation inside the recursive term. Anyone who has pushed a CTE past graph traversal has met those limits. A Lisp evaluator, with its eval and apply cycle, is a severe test of how much computation that model tolerates. The captured source does not confirm this, so treat it as the usual route rather than a verified detail.
