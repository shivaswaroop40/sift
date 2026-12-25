---
id: 3724dbc9b8
title: Zero-day breach at ScyllaDB exposed customer data and source code
original_title: ScyllaDB Cloud Breach Exposes Customer Data and Source Code
url: https://www.securityweek.com/scylladb-cloud-breach-exposes-customer-data-and-source-code/
source: SecurityWeek
kind: news
section: incidents
date: "2026-12-25"
published_at: "2026-12-24T12:19:04.000Z"
authors:
  - Ionut Arghire
comments: null
tags:
  - scylladb
  - breach
  - zero-day
  - supply-chain
  - source-code
  - cicd
  - news
why_read: >-
  The original adds detail on the intrusion into ScyllaDB's environments and the data that was
  exposed.
rank: 4
interest_score: 6.7
depth_score: 6
novelty_score: 8
utility_score: 6
scored: true
model: glm-5.3
---

A threat actor exploited a zero-day vulnerability to break into ScyllaDB's systems. The intrusion reached the company's development, CI/CD, and production environments. The breach exposed customer data and source code. This was a broad compromise of internal infrastructure, not an isolated system.

The reach into CI/CD is what makes this serious for practitioners. An attacker with build pipeline access can tamper with artifacts that ship to customers, turning one vendor breach into a supply chain incident. Exposed source code also gives the attacker material for finding further flaws. Customers will need to assess whether deployed software and credentials are affected.

The available report is brief. It does not name the product behind the zero-day, state when the intrusion began, or describe how ScyllaDB detected and removed the attacker. Those details will determine whether the exposed customer data includes credentials and whether shipped software was modified during the intrusion.
