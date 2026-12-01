---
id: c1cec9abc2
title: Astral's ty type checker for Python reaches 1.0 and is recommended for production
original_title: ty 1.0
url: https://simonwillison.net/2026/Dec/1/ty/
source: Simon Willison
kind: blog
section: languages-and-tools
date: "2026-12-01"
published_at: "2026-12-01T21:53:09.000Z"
authors: []
comments: null
tags:
  - python
  - type-checking
  - astral
  - ty
  - django
  - developer-tooling
  - blog
why_read: >-
  The original is a short pointer to Astral's announcement, so follow its link for the release notes
  and the benchmark detail the post leaves out.
rank: 2
interest_score: 7.7
depth_score: 6
novelty_score: 8
utility_score: 9
scored: true
model: claude-sonnet-5-5
---

Astral has released version 1.0 of ty, its fast type checker for Python, and now recommends it for production use. Simon Willison's link post quotes the announcement. It says ty is the default and most widely deployed type checker at OpenAI, covering many millions of lines of Python.

The quoted figures for OpenAI's migration are a median 24x speedup and a 73% reduction in peak memory use. These are Astral's numbers, reported second-hand. The post does not say what the baseline checker was, how the workloads were chosen, or how the median was calculated.

Django support is built in, but it requires the django-types package to be installed as well. Teams running Django codebases should note that extra dependency before assuming a drop-in switch.
