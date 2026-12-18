---
id: eae12ca271
title: Stolen developer token let attacker download 1Password customer account records
original_title: 1Password Hack Began With a Fake Job Interview and Led to Customer Account Data Theft
url: https://thehackernews.com/2026/12/1password-hack-began-with-fake-job.html
source: The Hacker News
kind: news
section: incidents
date: "2026-12-18"
published_at: "2026-12-18T06:04:58.000Z"
authors:
  - info@thehackernews.com (The Hacker News)
  - info@thehackernews.com (The Hacker News)
comments: null
tags:
  - 1password
  - developer-token
  - social-engineering
  - credential-theft
  - password-manager
  - news
why_read: >-
  You will get 1Password's own account of how a stolen developer token reached production and what
  was taken.
rank: 1
interest_score: 8
depth_score: 8
novelty_score: 8
utility_score: 8
scored: true
model: glm-5.3
---

An attacker used a stolen developer token to push unreviewed code to one of 1Password's production services and download customer account records, the password manager disclosed in two reports published yesterday. Responders rolled the service back after the theft. The company found no evidence that encrypted vaults or the keys that protect them were accessed or downloaded.

The mechanism matters as much as the target. A single developer token was enough to push unreviewed code into a production service, bypassing review controls entirely. Teams that grant developers standing production access, or that let tokens act on production without review, should treat those tokens as production credentials and watch how they are used.

The report title says the intrusion began with a fake job interview, which points to social engineering of a developer, but the disclosed detail on that stage is thin. How the token was stolen, and how many account records were taken, is not covered in the available text.
