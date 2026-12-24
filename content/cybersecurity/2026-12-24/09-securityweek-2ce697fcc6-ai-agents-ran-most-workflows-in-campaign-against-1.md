---
id: 2ce697fcc6
title: AI agents ran most workflows in campaign against 130 aerospace and defence firms
original_title: AI-Assisted Campaign Targets Aerospace and Defense Firms in US, Europe
url: >-
  https://www.securityweek.com/ai-assisted-campaign-targets-aerospace-and-defense-firms-in-us-europe/
source: SecurityWeek
kind: news
section: threat-research
date: "2026-12-24"
published_at: "2026-12-23T13:49:52.000Z"
authors:
  - Ionut Arghire
comments: null
tags:
  - ai-agents
  - aerospace
  - defence
  - artifactory
  - reconnaissance
  - news
why_read: >-
  The Hunt.io report shows how AI agents ran reconnaissance and exploitation at scale, and which
  exposed services they actually breached.
rank: 9
interest_score: 5.7
depth_score: 5
novelty_score: 7
utility_score: 5
scored: true
model: glm-5.3
---

Hunt.io uncovered an AI-assisted campaign that targeted more than 130 aerospace and defence organizations in the US and Europe between October and November. Four exposed servers holding roughly 30,000 files revealed the operation. AI agents executed most workflows, while a human seeded target lists and set the scope. The infrastructure ran Hermes on DeepSeek and Grok backends and Artex on DeepSeek, likely one operator or a linked group.

The agents produced real results. They tested around 320 JFrog Artifactory servers and gained administrative access to 138, with command execution recorded on dozens of instances, including one at a European aerospace manufacturer. Hermes enumerated 457 assets at a network test and measurement company and harvested 1,000 employee email addresses. The Artex node listed 130 target organizations, tested 42, and produced findings on 26. It held 22,950 items totalling 4.39 GB.

The campaign also probed AI platforms. Hunt.io recovered eleven scripts aimed at a major US defence contractor's internal AI assistant, plus a recording of its sign-in screen taken before authentication, with no evidence of access to conversations. Agents found two exposed Open WebUI instances at one of three US national laboratories. Other hits, including a password manager, were scanner false positives. Two claimed RCE events were PHP canary tests with benign results.

Chinese-language materials appeared on all four nodes, but Hunt.io has not attributed the activity to a specific group. A census script named Collins Aerospace, RTX, Raytheon and UTC, though a note said no packets were sent to any target. The firm shared its findings with CISA and the relevant national CERTs before publishing.
