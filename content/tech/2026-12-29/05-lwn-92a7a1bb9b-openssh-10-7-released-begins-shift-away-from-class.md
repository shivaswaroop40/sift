---
id: 92a7a1bb9b
title: OpenSSH 10.7 released, begins shift away from classical cryptography
original_title: OpenSSH 10.7 released
url: https://lwn.net/Articles/1116736/
source: LWN
kind: news
section: security
date: "2026-12-29"
published_at: "2026-12-28T15:12:20.000Z"
authors:
  - corbet
comments: null
tags:
  - openssh
  - ssh
  - post-quantum
  - cryptography
  - security
  - release
  - news
why_read: >-
  The original sets out OpenSSH's post-quantum migration policy and points to the full change list
  behind the 10.7 release.
rank: 5
interest_score: 7.3
depth_score: 6
novelty_score: 8
utility_score: 8
scored: true
model: glm-5.3
---

OpenSSH 10.7 is out, and the project describes it as containing "an unprecedented number of bug fixes". The release also marks its initial response to doubts about classical cryptography, naming finite field cryptography and elliptic curve cryptography over 256-bit prime fields as the specific concern. Alongside the fixes, the change list adds new cryptographic algorithms and general security tightening.

The stated policy has three parts. Move to post-quantum cryptography as quickly as possible. Where that is not immediately practical, prefer interim classical algorithms with a larger security margin. Deprecate classical algorithms fastest where the margin is smallest. For teams running SSH across fleets, that signals churn ahead in the algorithms OpenSSH negotiates, and a growing risk that older peers fail to connect as deprecations land.

The announcement is short on specifics. It does not name the new algorithms, give a schedule for the deprecations, or say which classical methods lose support first. The full change list, which the article describes as long, is where those details live.
