---
id: 9cde1950ee
title: Thousands of iPhones infected by P7 stealer that hides C2 in brand logos
original_title: Thousands of iPhones Infected With Malware That Reads C2 Addresses Hidden in Brand Logos
url: https://thehackernews.com/2026/12/thousands-of-iphones-infected-with.html
source: The Hacker News
kind: news
section: threat-research
date: "2026-12-30"
published_at: "2026-12-30T07:57:59.000Z"
authors:
  - info@thehackernews.com (The Hacker News)
  - info@thehackernews.com (The Hacker News)
comments: null
tags:
  - malware
  - ios
  - data-stealer
  - c2
  - mobile-security
  - news
why_read: >-
  The original article expands on the P7 campaign, its scale, and how the logo-based C2 concealment
  works.
rank: 2
interest_score: 7.3
depth_score: 7
novelty_score: 8
utility_score: 7
scored: true
model: glm-5.3
---

An active campaign has infected thousands of iPhones across more than 90 countries and territories in late December 2026. The data stealer, named P7, reads its command-and-control addresses from stolen images of well-known brand logos. It is equipped to steal passwords, cryptocurrency wallet data, and WeChat messages, and to transmit that data to the servers hidden in those images.

The logo concealment matters for defence. C2 addresses held inside images that resemble ordinary brand assets are not caught by simple domain and IP blocking, and filtering anything brand-related risks breaking legitimate traffic. The scale also challenges the assumption that iOS fleets face little commodity malware risk. Passwords, wallet data, and WeChat history are all directly monetisable, so exfiltration means immediate loss for users.

The available text is thin on operational detail. It does not say how P7 reaches devices, whether a specific iOS flaw is exploited, who runs the campaign, or which brands' logos are abused. No indicators of compromise appear in the excerpt. Treat this as an early alert rather than a full incident report.
