---
id: 7b989aa6e7
title: Raspberry Pi OS images to be rebuilt daily and ship without a browser
original_title: A new approach to Raspberry Pi OS releases
url: https://lwn.net/Articles/1110588/
source: LWN
kind: news
section: industry
date: "2026-11-30"
published_at: "2026-11-30T15:50:36.000Z"
authors:
  - jzb
comments: null
tags:
  - raspberry-pi
  - raspberry-pi-os
  - security
  - linux
  - browsers
  - release-engineering
  - news
why_read: >-
  You get the short announcement text from Raspberry Pi, including its own reasoning for daily
  images and for dropping the preinstalled browsers.
rank: 10
interest_score: 5.7
depth_score: 5
novelty_score: 7
utility_score: 5
scored: true
model: claude-sonnet-5-5
---

Raspberry Pi has changed how it releases Raspberry Pi OS. Images on the downloads page will now be updated every day, rather than every few months after significant changes. The company says a fresh download should include patches released within the last couple of days.

Chromium and Firefox are also gone from the images. The first-boot wizard used to ask which browser to make the default. It now offers to install one of them. Users who never need a browser will have none on the system.

The stated reason is the influx of security vulnerabilities discovered by LLMs, and the fact that a significant proportion of exploits are found in browsers. Raspberry Pi still tells users to keep updating regularly after installation.
