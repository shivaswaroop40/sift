---
id: e4cfdc0442
title: Critical RabbitMQ OAuth2 flaw lets attackers mint admin tokens without credentials
original_title: Critical RabbitMQ OAuth2 Flaw Could Grant Admin Access Without Credentials
url: https://thehackernews.com/2026/11/critical-rabbitmq-oauth2-flaw-could.html
source: The Hacker News
kind: news
section: vulnerabilities
date: "2026-11-30"
published_at: "2026-11-30T12:23:02.000Z"
authors:
  - info@thehackernews.com (The Hacker News)
  - info@thehackernews.com (The Hacker News)
comments: null
tags:
  - rabbitmq
  - oauth2
  - authentication-bypass
  - message-broker
  - patching
  - news
why_read: >-
  Read the original for the advisory identifier and the fixed versions, then check whether your
  RabbitMQ management port is reachable and uses OAuth2 login.
rank: 2
interest_score: 7.7
depth_score: 6
novelty_score: 8
utility_score: 9
scored: true
model: claude-sonnet-5-5
---

A critical vulnerability in the RabbitMQ message broker lets anyone who can reach the management port mint privileged access tokens without credentials. It affects deployments that use the management plugin's OAuth2 login. The flaw is tracked as GHSA-cfvg-5q96-8mhm.

The maintainers disclosed the issue late last week. Fixed releases 4.4.1 and 4.3.8 have been available since November 16. The source text is truncated, so details such as the severity score, the exact mechanism and any exploitation in the wild are not available here.
