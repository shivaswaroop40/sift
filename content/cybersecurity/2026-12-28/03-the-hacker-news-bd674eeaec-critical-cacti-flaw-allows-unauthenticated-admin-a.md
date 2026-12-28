---
id: bd674eeaec
title: Critical Cacti flaw allows unauthenticated admin account creation on some nginx setups
original_title: Critical Cacti Flaw Lets Attackers Create Admin Accounts Without Logging In on Some Nginx Setups
url: https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html
source: The Hacker News
kind: news
section: vulnerabilities
date: "2026-12-28"
published_at: "2026-12-28T05:46:55.000Z"
authors:
  - info@thehackernews.com (The Hacker News)
  - info@thehackernews.com (The Hacker News)
comments: null
tags:
  - cacti
  - nginx
  - php-fpm
  - authentication-bypass
  - vulnerability
  - news
why_read: >-
  You will get the affected Cacti versions and the exact nginx PHP-FPM condition that enables
  unauthenticated admin account creation.
rank: 3
interest_score: 7
depth_score: 6
novelty_score: 8
utility_score: 7
scored: true
model: glm-5.3
---

A researcher has found a critical flaw in the Cacti network monitoring tool that lets an attacker with no login create a permanent administrator account. The advisory, published yesterday on the Cacti project's GitHub page, lists versions 1.2.0 through 1.2.31 as affected. The bypass works only where nginx hands requests to PHP-FPM without first checking that the requested file exists.

The nginx condition matters as much as the version. An affected Cacti release is exposed only when nginx forwards requests to PHP-FPM without verifying that the file exists, so engineers need to check the web server configuration as well as the Cacti version. The account created is permanent, so an attacker keeps administrative access rather than a single session.

The available text cuts off before the severity score, so no CVSS rating or fixed version is stated here. The confirmed facts are the affected version range and the nginx condition. The full advisory sits on the Cacti project's GitHub page.
