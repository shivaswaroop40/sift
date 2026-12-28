---
id: 3ba0f97cc3
title: Unauthenticated RCE flaw hits Apache ActiveMQ Classic brokers with WebSocket enabled
original_title: Critical Apache ActiveMQ Flaw Allows Unauthenticated RCE on Brokers with WebSockets Enabled
url: https://thehackernews.com/2026/12/critical-apache-activemq-flaw-allows.html
source: The Hacker News
kind: news
section: vulnerabilities
date: "2026-12-28"
published_at: "2026-12-28T04:16:20.000Z"
authors:
  - info@thehackernews.com (The Hacker News)
  - info@thehackernews.com (The Hacker News)
comments: null
tags:
  - activemq
  - rce
  - websocket
  - apache
  - patching
  - news
why_read: >-
  You get the fixed versions, the exploitation condition, and the Airflow advisory count, though the
  piece cuts off before the CVE.
rank: 4
interest_score: 7
depth_score: 6
novelty_score: 8
utility_score: 7
scored: true
model: glm-5.3
---

Apache has disclosed a critical flaw in the ActiveMQ Classic message broker. An attacker can run code without logging in on any installation that keeps a WebSocket connector enabled and reachable. Fixed releases 5.19.13 and 6.4.1 were already out when Apache disclosed the flaw over the weekend. Apache also published 11 advisories for Airflow provider packages at the same time.

Unauthenticated code execution on a message broker is a direct path to full compromise. Brokers often sit between internal services and carry application traffic and credentials. Operators should check whether any ActiveMQ Classic broker exposes a WebSocket connector, then upgrade to 5.19.13 or 6.4.1. A connector reachable from untrusted networks raises the urgency considerably.

The report text is truncated. It cuts off before the CVE identifier, the affected version ranges, or any detail on the exploitation mechanism. The WebSocket condition is the only reliable exposure indicator in the source. Confirm the CVE and the exact vulnerable versions against the official Apache advisory before scoping the patch work.
