---
id: f3dc822c7d
title: Poettering says systemd's new features will be varlink-only, with D-Bus maintained
original_title: "[$] A native API for Linux configuration: varlink + systemd"
url: https://lwn.net/Articles/1107815/
source: LWN
kind: news
section: systems
date: "2026-12-08"
published_at: "2026-12-07T17:36:05.000Z"
authors:
  - jake
comments: null
tags:
  - systemd
  - varlink
  - d-bus
  - linux
  - ipc
  - api-design
  - news
why_read: >-
  Read the full LWN piece for Poettering's reasoning on varlink's design and how it fits a native
  Linux configuration API, which the excerpt does not cover.
rank: 8
interest_score: 6.7
depth_score: 7
novelty_score: 7
utility_score: 6
scored: true
model: claude-sonnet-5-5
---

At Open Source Summit Europe in Prague, Lennart Poettering presented varlink, an interprocess-communication mechanism. He described how systemd is using it to offer remote-access APIs for controlling Linux systems. Varlink is fairly minimal, in contrast to D-Bus.

According to the article, D-Bus is effectively being replaced in systemd. Existing D-Bus functionality is being kept, but new features are likely to be varlink-only. Poettering also believes more projects should adopt varlink, though the source text is cut off before the reasoning.
