---
id: 5b62afa979
title: AT Protocol opens public beta of Spaces for private, group-shared data
original_title: "AT Protocol: The Spaces Public Beta is Now Live"
url: https://simonwillison.net/2026/Dec/1/at-protocol-spaces/
source: Simon Willison
kind: blog
section: systems
date: "2026-12-01"
published_at: "2026-12-01T20:48:54.000Z"
authors: []
comments: null
tags:
  - atproto
  - bluesky
  - decentralisation
  - access-control
  - protocols
  - blog
why_read: >-
  The original is a short pointer to the official announcement, which is where to look for how
  Spaces handles membership and private data on a PDS.
rank: 11
interest_score: 6.7
depth_score: 6
novelty_score: 8
utility_score: 6
scored: true
model: claude-sonnet-5-5
---

AT Protocol, the open standard behind Bluesky, has released a public beta of Spaces. Until now everything published on the protocol was public and widely mirrored across the network. Spaces adds a model for private and selectively shared data, aimed at applications where data goes to a chosen group rather than the whole internet.

Data stays on the user's Personal Data Server (PDS). The free Bluesky-hosted bsky.social is by far the most popular one. A PDS can now hold private data attached to a "space", which is effectively a group. Other users who become members gain permission to read that data from your PDS.

Simon Willison calls it a platform to build on rather than an end-user feature. The announcement says a space could be as small as a personal journal or as large as a community of millions. The source does not cover the access-control mechanism, encryption or how membership is managed, so those details remain unclear.
