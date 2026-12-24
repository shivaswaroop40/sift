---
id: fcb18e11e0
title: Python's iterator protocol turns 25 after shipping in Python 2.2
original_title: "[$] 25 years of iterables and iterators in Python"
url: https://lwn.net/Articles/1115141/
source: LWN
kind: news
section: languages-and-tools
date: "2026-12-24"
published_at: "2026-12-23T14:38:37.000Z"
authors:
  - jake
comments: null
tags:
  - python
  - iterators
  - language-design
  - history
  - news
why_read: >-
  The original traces the protocol's design from Python 2.2 onward and explains where looping
  helpers like enumerate() came from.
rank: 8
interest_score: 6.7
depth_score: 8
novelty_score: 6
utility_score: 6
scored: true
model: glm-5.3
---

LWN has published a retrospective on Python's iterator protocol, which shipped with Python 2.2 in December 2001. The protocol sits underneath for loops, list comprehensions, tuple unpacking, and iterable unpacking with *. Despite that reach, introductory Python courses rarely teach it. The article reads this as a measure of success, since most users run for loops every day without ever meeting the iterators that power them.

The protocol is load-bearing rather than trivia for anyone who writes Python. Four pieces of everyday syntax depend on it, yet its success is measured by how little it gets taught. The article also ties its design to the prevalence of looping helpers such as enumerate(), which most developers use without asking where they came from.

The excerpt is short and cuts off mid-sentence, so the fuller design history sits behind the link. The piece is a paid LWN feature, marked with a dollar sign, and the visible portion covers only the protocol's reach and its teaching gap.
