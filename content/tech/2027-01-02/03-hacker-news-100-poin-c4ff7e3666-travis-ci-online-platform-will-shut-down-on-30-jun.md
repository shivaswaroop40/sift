---
id: c4ff7e3666
title: Travis CI online platform will shut down on 30 June 2027
original_title: "Tell HN: Travis CI shutting down by July 2027"
url: https://news.ycombinator.com/item?id=51150413
source: Hacker News (100+ points)
kind: community
section: industry
date: "2027-01-02"
published_at: "2027-01-01T18:48:35.000Z"
authors:
  - smsm42
comments: https://news.ycombinator.com/item?id=51150413
tags:
  - travis-ci
  - ci-cd
  - shutdown
  - jenkins
  - github-actions
  - community
why_read: >-
  The original thread carries the full shutdown notice plus practitioner debate on migration
  targets, from GitHub Actions to self-hosted Jenkins.
rank: 3
interest_score: 6.3
depth_score: 3
novelty_score: 8
utility_score: 8
scored: true
model: glm-5.3
---

Travis CI has told customers its hosted CI/CD platform will no longer be available after 30 June 2027. The notice, shared on Hacker News by a long-time user, cites significant changes in the competitive market. Service continues as normal until the shutdown date. That gives affected teams roughly two years to move their pipelines.

Travis was the default CI for open source projects around 2015, before GitHub and Bitbucket built pipelines into their own platforms. Commenters trace its decline to an acquisition by a B2B conglomerate that cut the generous free tiers for FOSS which had driven adoption. For anyone still running builds on Travis, this is a forced migration with a long but firm deadline.

The thread also covers where to go next. One commenter who set up a fresh Jenkins server reports fast job starts compared with GitHub Actions, plus coverage and JUnit results in the UI. Others argue self-hosting is now cheap if you have spare hardware, though one warns that AI-assisted building is leaving teams with systems they struggle to understand.
