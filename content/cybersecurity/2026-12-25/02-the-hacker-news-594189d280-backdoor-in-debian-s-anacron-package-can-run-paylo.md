---
id: 594189d280
title: Backdoor in Debian's anacron package can run payload with root privileges
original_title: Google Uncovers Linux Backdoor Hidden in Anacron Package Shipped with Ubuntu and Debian
url: https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html
source: The Hacker News
kind: news
section: cloud-and-supply-chain
date: "2026-12-25"
published_at: "2026-12-25T05:46:28.000Z"
authors:
  - info@thehackernews.com (The Hacker News)
  - info@thehackernews.com (The Hacker News)
comments: null
tags:
  - backdoor
  - debian
  - ubuntu
  - anacron
  - supply-chain
  - linux
  - news
why_read: >-
  The oss-security disclosure names the affected anacron versions and describes the root-privilege
  payload capability.
rank: 2
interest_score: 8
depth_score: 6
novelty_score: 9
utility_score: 9
scored: true
model: glm-5.3
---

Google security researcher Charlie Schaezlein has disclosed a backdoor inserted into Debian's anacron package. The modification was made in December 2025 and affects versions 2.3-46 through 2.3-53. The package also ships with Ubuntu. Schaezlein reported the finding on the oss-security mailing list.

Anacron is a Linux time-based job scheduler that runs jobs as root. A backdoor in this package gives an attacker root-level execution on any host that installed an affected build. Engineers running Debian or Ubuntu should check which anacron version is installed and treat the affected range as suspect until it is verified.

The public detail is limited. The source text is truncated, so it does not yet explain how the modification was inserted, how the payload is selected, or whether affected builds reached distribution mirrors.
