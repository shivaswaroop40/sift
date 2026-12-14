---
id: afda90fc33
title: HCP Terraform down five days after unauthorised access, return set for Monday
original_title: HashiCorp HCP Terraform is still down after the weekend
url: https://status.hashicorp.com
source: Hacker News (100+ points)
kind: community
section: infrastructure
date: "2026-12-14"
published_at: "2026-12-14T12:58:59.000Z"
authors:
  - Atreiden
comments: https://news.ycombinator.com/item?id=50889233
tags:
  - hashicorp
  - terraform
  - security-incident
  - outage
  - vault
  - community
why_read: >-
  The status page carries the official restoration timeline, the tenant re-enable requirement, and
  the current state of the Vault Dedicated and Infragraph degradations.
rank: 12
interest_score: 6.3
depth_score: 4
novelty_score: 8
utility_score: 7
scored: true
model: glm-5.3
---

HashiCorp has identified unauthorised access inside the HCP Terraform environment, formerly Terraform Cloud. The incident, which also covers HCP Waypoint, has kept the service suspended for five days. The status page gives a return time of 8pm Eastern on Monday 14 December 2026. On restoration, a new feature will require each customer to re-enable operations for their tenant before work resumes.

HCP Terraform is the hosted control plane for Terraform state and runs. Teams on the SaaS have had no way to execute plans and applies for most of a week, which blocks provisioning pipelines that depend on it. The re-enable requirement puts the decision to resume in customer hands, which fits a recovery from suspected compromise but adds manual verification to the path back.

Two further degradations have run for three days on the same page. HCP Vault Dedicated customers cannot restore clusters from backups, fail back after disaster recovery, or create, expand and upgrade clusters; existing clusters and DR failover still work. HCP Infragraph snapshot scheduling is also failing. The page does not say whether these connect to the Terraform incident, nor what the unauthorised access involved.
