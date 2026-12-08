---
id: "2620991703"
title: HashiCorp finds suspicious activity in its CI systems and pauses new software releases
original_title: HashiCorp Has Been Breached
url: https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844
source: Hacker News (100+ points)
kind: community
section: security
date: "2026-12-08"
published_at: "2026-12-08T12:57:15.000Z"
authors:
  - Arqu
comments: https://news.ycombinator.com/item?id=50807594
tags:
  - hashicorp
  - terraform
  - supply-chain
  - security-incident
  - ci
  - code-signing
  - community
why_read: >-
  You get the indicators of compromise and HashiCorp's interim guidance in full, which you can check
  against your own CI logs and upgrade automation.
rank: 3
interest_score: 7.3
depth_score: 5
novelty_score: 9
utility_score: 8
scored: true
model: claude-sonnet-5-5
---

HashiCorp said on 7 December 2026 that it spotted potentially malicious activity in its CI systems on 5 December. It is checking whether credentials used for building, signing and distributing software were accessed. It has not found evidence that published community or enterprise releases were compromised, but says validation is ongoing.

As a precaution, HashiCorp is restricting new software releases while it rotates credentials. It advises users to review logs against the listed indicators of compromise, pin Terraform dependencies with lock files, use only official channels such as the Terraform Registry, and hold off on automated upgrades of Terraform, providers and other HashiCorp software.

The concern for platform teams is the signing credentials. If they were exposed, a trusted artefact could be malicious even if the build pipeline looks normal. HashiCorp has not said that happened. The bulletin gives three IP addresses and two domains but no detail on how the intrusion occurred or how far it reached.

The bulletin links earlier incidents, including the 2021 Codecov event that exposed a HashiCorp GPG key. The advice to pause automated upgrades is the part that needs action now.
