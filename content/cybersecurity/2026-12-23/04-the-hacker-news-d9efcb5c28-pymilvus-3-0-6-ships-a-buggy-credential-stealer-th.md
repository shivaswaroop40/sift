---
id: d9efcb5c28
title: PyMilvus 3.0.6 ships a buggy credential stealer through its own release pipeline
original_title: Hackers Abuse PyMilvus Release Pipeline to Target Cloud and AI Developer Credentials
url: https://thehackernews.com/2026/12/hackers-abuse-pymilvus-release-pipeline.html
source: The Hacker News
kind: news
section: cloud-and-supply-chain
date: "2026-12-23"
published_at: "2026-12-22T14:53:38.000Z"
authors:
  - info@thehackernews.com (The Hacker News)
  - info@thehackernews.com (The Hacker News)
comments: null
tags:
  - supply-chain
  - pypi
  - pymilvus
  - credential-stealer
  - milvus
  - news
why_read: >-
  The original details what the credential stealer targets and how it entered the official release
  pipeline.
rank: 4
interest_score: 8
depth_score: 7
novelty_score: 9
utility_score: 8
scored: true
model: glm-5.3
---

Researchers at Aikido, Endor Labs, JFrog, OX Security, SafeDep, Socket and StepSecurity have disclosed a supply chain attack on PyMilvus, the official Python SDK for Zilliz's open-source Milvus vector database. Version 3.0.6 of the package on PyPI ships with a buggy credential stealer. The malicious code was distributed through the project's own release pipeline.

PyMilvus is the official client for Milvus, a vector database used in AI applications, so installs carry implicit trust. Malicious code inside an official release evades the signals engineers rely on, such as the exact package name and the official publisher. Teams that pulled 3.0.6 should treat cloud and AI developer credentials as exposed and rotate them.

The stealer is described as buggy, which may limit what it collected, but that does not change the response. How the release pipeline was compromised is not clear from the available disclosure. Until the entry point is known, other releases from the same pipeline deserve scrutiny.
