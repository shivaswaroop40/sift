---
id: 3b51a24909
title: Wiz autonomous testing finds access control and auth flaws dominate verified cloud findings
original_title: What Autonomous Offensive Testing Reveals About Modern Cloud Exploitability
url: https://www.wiz.io/blog/ai-offensive-security-report-key-takeaways
source: Wiz Blog
kind: research
section: cloud-and-supply-chain
date: "2026-12-08"
published_at: "2026-12-08T14:30:03.000Z"
authors:
  - Wiz Team
  - Wiz Team
comments: null
tags:
  - cloud-security
  - autonomous-testing
  - access-control
  - vulnerability-management
  - wiz
  - research
why_read: >-
  You get Wiz's breakdown of which flaw classes autonomous testing finds first, plus remediation
  timing figures, though the data comes from the vendor's own customers and product.
rank: 12
interest_score: 6.7
depth_score: 6
novelty_score: 7
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

Wiz Research analysed telemetry from initial autonomous assessments by its Red Agent across hundreds of enterprise cloud tenants and tens of thousands of findings. Among environments with verified Critical vulnerabilities, 36% found the first one within an hour and 52% within 24 hours. The median time was 14 hours, and the median count was 3 Criticals.

Access control and exposure failures made up 52% of verified findings, authentication bypasses 22% and secrets exposure 18%. SQL/NoSQL injection (5%) and remote code execution (4%) were a small minority. Of findings exposing PII, 55% involved employee records, against 30% user PII and 12% customer PII.

Wiz says verified proof-of-concept evidence speeds fixes. Across more than 30,000 resolved findings over 90 days, median time to remediate was 4.5 days. Verified Criticals closed in a median of 5.9 days, against the 43-day critical CVE baseline in the 2026 Verizon DBIR.
