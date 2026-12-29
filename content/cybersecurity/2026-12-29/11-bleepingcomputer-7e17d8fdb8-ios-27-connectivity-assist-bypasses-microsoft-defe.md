---
id: 7e17d8fdb8
title: iOS 27 Connectivity Assist bypasses Microsoft Defender web blocks on iPhones
original_title: Microsoft Defender fails to block malicious sites on iPhones
url: >-
  https://www.bleepingcomputer.com/news/microsoft/microsoft-defender-fails-to-block-malicious-sites-on-iphones/
source: BleepingComputer
kind: news
section: defence
date: "2026-12-29"
published_at: "2026-12-29T10:56:50.000Z"
authors:
  - Sergiu Gatlan
comments: null
tags:
  - ios
  - microsoft-defender
  - web-protection
  - connectivity-assist
  - bypass
  - news
why_read: >-
  Microsoft's advisory spells out the exact per-device and per-network steps to disable Connectivity
  Assist until a fix ships.
rank: 11
interest_score: 5.3
depth_score: 4
novelty_score: 6
utility_score: 6
scored: true
model: glm-5.3
---

Microsoft has warned customers that websites blocked by Microsoft Defender for Endpoint Web Protection can still open on iPhones running iOS 27. Apple's new Connectivity Assist feature switches website requests from Wi-Fi to cellular data when the Wi-Fi connection is weak or unusable, and that switch opens sites Web Protection has blocked. Defender still reports the sites as blocked.

This matters because blocked phishing and malicious sites, and any sites the organisation has restricted, stay reachable on corporate iPhones while Defender's reporting shows them as blocked. There is no central fix. The workaround is a device-level configuration change, so IT teams must ask each user to turn Connectivity Assist off by hand.

The steps are Settings, then Wi-Fi, then turn off Connectivity Assist for the device. Users must then tap the info icon next to each connected Wi-Fi network and turn it off there as well. Microsoft disclosed the issue in a Microsoft 365 Message Center alert on Christmas Eve and has not given a timeline for a proper fix.
