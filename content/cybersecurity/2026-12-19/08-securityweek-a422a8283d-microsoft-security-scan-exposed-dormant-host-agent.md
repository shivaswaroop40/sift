---
id: a422a8283d
title: Microsoft security scan exposed dormant Host Agent bug behind Azure outage
original_title: Microsoft Security Scan Triggered Major Azure Outage
url: https://www.securityweek.com/microsoft-security-scan-triggered-major-azure-outage/
source: SecurityWeek
kind: news
section: incidents
date: "2026-12-19"
published_at: "2026-12-18T12:53:57.000Z"
authors:
  - Eduard Kovacs
comments: null
tags:
  - azure
  - outage
  - microsoft
  - host-agent
  - postmortem
  - cloud-availability
  - news
why_read: >-
  The original report gives the Host Agent failure mechanism, the recovery timeline, and Microsoft's
  staged plan for future scans.
rank: 8
interest_score: 7
depth_score: 6
novelty_score: 8
utility_score: 7
scored: true
model: glm-5.3
---

Microsoft has revealed that the major Azure outage on December 13-14 was triggered by an internal security scan. The scan exposed a dormant bug in the Host Agent, which monitors and manages server health. Azure then automatically disabled affected storage servers to protect customer data. The disruption spanned multiple cloud regions and affected more than two dozen services, including Key Vault, Kubernetes, DevOps, VMs and databases.

For platform teams, the incident shows how internal security tooling can trigger production failures at cloud scale. The scan finished roughly one hour into the outage, but recovery took far longer. More than 99.9% of affected data became accessible again within roughly 11 hours, and all customer impact was eliminated after approximately 18.5 hours.

Microsoft found no evidence of malicious activity or unauthorized access, and says customer data durability was not at risk. Requests retried after recovery completed successfully. The company has not said how many customers were affected. A permanent software fix is not expected to complete rollout until April 2027, and future iterations of the problematic scan will be introduced in stages.
