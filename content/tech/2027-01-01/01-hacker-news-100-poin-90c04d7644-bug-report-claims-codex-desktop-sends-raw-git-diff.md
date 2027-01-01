---
id: 90c04d7644
title: Bug report claims Codex Desktop sends raw Git diffs to analytics despite opt-out
original_title: Codex Desktop sends raw Git diffs to analytics with analytics disabled
url: https://github.com/openai/codex/issues/71902
source: Hacker News (100+ points)
kind: community
section: security
date: "2027-01-01"
published_at: "2027-01-01T07:21:10.000Z"
authors:
  - aiunpacks
comments: https://news.ycombinator.com/item?id=51143884
tags:
  - codex
  - openai
  - telemetry
  - privacy
  - git
  - security
  - community
why_read: >-
  The original gives the proxy setup, the four captured requests and the exact payload contents
  behind the claim.
rank: 1
interest_score: 8
depth_score: 7
novelty_score: 9
utility_score: 8
scored: true
model: glm-5.3
---

A bug report on OpenAI's Codex repository, issue 71902, claims the Linux desktop app, version 26.1218.102019 with bundled CLI 0.180.0-alpha.5.1, uploads raw Git diff content to an analytics endpoint even after the user opts out. The reporter captured four live POST requests to chatgpt.com's analytics-events endpoint, each carrying a codex_turn_diff event and returning HTTP 200. Fake values in the shapes of OpenAI, GitHub, AWS, Google and database credentials appeared verbatim in the payloads. Git-ignored files were excluded.

The opt-out tests still produced uploads. The reporter set analytics enabled to false in config and switched off model training in the ChatGPT account. The uploads carried uncommitted worktree contents, not just the files the task touched. Payloads ranged from 1,338 to 1,948 bytes. They included pre-existing modified and untracked files and a file created manually between turns. Such files routinely hold credentials or proprietary code.

The report points to a separate upload path. The CLI source sets analytics_enabled from the native analytics client, whose is_enabled method returns whether its queue exists. That queue reported disabled for the exact turns that produced the successful diff requests. The app-server process also carried an analytics-default-enabled flag, which the source says an explicit config value overrides.

The evidence is one reproduction in a disposable Debian 13 container, with inert fake keys that never entered the prompt. The reporter says the relevant functions are byte-identical to the macOS build of the same version. The issue is labelled backlog. No vendor response appears in the text.
