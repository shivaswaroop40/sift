---
id: a59b186e69
title: GitHub explains how to add custom CodeQL queries to Code Scanning
original_title: Adding custom CodeQL queries to Code Scanning
url: https://blog.github.com/security/adding-custom-codeql-queries-to-code-scanning/
source: GitHub Blog
kind: blog
section: security
date: "2026-12-19"
published_at: "2026-12-18T16:00:00.000Z"
authors:
  - Sylwia Budzynska
comments: null
tags:
  - codeql
  - static-analysis
  - code-scanning
  - security
  - github
  - blog
why_read: >-
  The original covers how to add custom CodeQL queries to Code Scanning and how the CodeQL database
  model underpins them.
rank: 12
interest_score: 5.7
depth_score: 6
novelty_score: 5
utility_score: 6
scored: true
model: glm-5.3
---

GitHub has published a walkthrough on adding custom CodeQL queries to Code Scanning. CodeQL is the static analysis tool built into the feature. The default setting is sufficient in most cases, but GitHub points to situations where you want to catch bug classes specific to your codebase. CodeQL works by parsing source code into a database of facts about that code, a CodeQL database, and then running queries against it.

For teams whose codebases carry bug classes the default queries miss, custom queries are the way to catch them inside the same Code Scanning setup rather than waiting on upstream packs. The database model is the mechanism worth noting. CodeQL turns source into facts first, so a query targets the structure of the code rather than its raw text, and the post covers how to plug such queries into the scanning workflow.
