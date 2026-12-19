---
id: 9cce6fb9a5
title: Git v2.98.0 second release candidate carries groundwork for 3.0 and SHA-256 default
original_title: "[$] Git prepares for its 3.0 release"
url: https://lwn.net/Articles/1113183/
source: LWN
kind: news
section: languages-and-tools
date: "2026-12-19"
published_at: "2026-12-18T14:53:37.000Z"
authors:
  - daroc
comments: null
tags:
  - git
  - sha-256
  - version-control
  - release-candidate
  - news
why_read: >-
  The original covers the v2.98.0 release candidates and the state of the planned 3.0, including the
  SHA-256 default.
rank: 6
interest_score: 6.7
depth_score: 6
novelty_score: 7
utility_score: 7
scored: true
model: glm-5.3
---

Junio C. Hamano announced the second release candidate for Git v2.98.0 on December 15. The release adds a number of new features and carries preparatory work for version 3.0, a release that has been planned for some time. The plan includes making SHA-256 hashes the default.

The hash change is the consequential item. The ecosystem may not be ready for SHA-256 as the default, which makes compatibility the open question around 3.0 rather than the new features. Anyone running Git infrastructure or tooling tied to current defaults should watch how the transition is staged and timed.
