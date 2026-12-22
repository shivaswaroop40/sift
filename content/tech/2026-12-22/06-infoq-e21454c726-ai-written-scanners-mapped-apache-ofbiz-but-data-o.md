---
id: e21454c726
title: AI-written scanners mapped Apache OFBiz, but data ownership calls stayed human
original_title: >-
  Article: AI-Assisted Discovery of Legacy Systems: Recovering Business Context and System Structure
  in Apache OFBiz
url: >-
  https://www.infoq.com/articles/ai-legacy-system-discovery-ofbiz/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: InfoQ
kind: news
section: ai-and-ml
date: "2026-12-22"
published_at: "2026-12-22T09:00:00.000Z"
authors:
  - Ashok Patidar
  - David Gagne
  - Joshua Hoke
  - Leela Kumili
comments: null
tags:
  - ai-agents
  - legacy-modernization
  - apache-ofbiz
  - code-discovery
  - erp
  - news
why_read: >-
  You will get a worked method for using an AI agent to map a legacy ERP, plus the points where
  human judgment still decides.
rank: 6
interest_score: 6.7
depth_score: 7
novelty_score: 6
utility_score: 7
scored: true
model: glm-5.3
---

A QCon architect-program cohort used a single Claude agent in a guided conversation to map Apache OFBiz, an open-source ERP covering inventory, accounting, orders and manufacturing. Their business frame was a mid-size retailer wanting ship-from-store fulfilment, where every order-handling change takes weeks because orders, inventory and payments are built and released together. The agent wrote scanners for the code and configuration rather than reading it directly, producing repeatable maps of modules and dependencies that engineers can verify.

Discovery is the expensive part of modernization. Specialists can spend months reconstructing what a system does before development starts. The authors argue that clear business goals, captured in an Architecture Inception Canvas, tell the agent which workflows to map and which details to ignore. They scoped the case study to the order-to-payment workflow. Agent output is treated as hypothesis, and every finding was checked against the implementation.

Human judgment still decides the hard parts. Nine OFBiz components reference the order header, and the code alone cannot show which one should own it. The authors suggest starting with a capability that mostly reads shared data, and keeping the legacy system as the source of truth while a new service runs alongside. That turns a risky cutover into a series of small, reversible steps.
