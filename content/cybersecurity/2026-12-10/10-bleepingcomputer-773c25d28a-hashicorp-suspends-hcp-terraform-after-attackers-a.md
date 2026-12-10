---
id: 773c25d28a
title: HashiCorp suspends HCP Terraform after attackers access its cloud environment
original_title: HashiCorp confirms Terraform cloud breach, suspends services
url: >-
  https://www.bleepingcomputer.com/news/security/hashicorp-confirms-terraform-cloud-breach-suspends-services/
source: BleepingComputer
kind: news
section: cloud-and-supply-chain
date: "2026-12-10"
published_at: "2026-12-09T23:05:10.000Z"
authors:
  - Lawrence Abrams
comments: null
tags:
  - hashicorp
  - terraform
  - supply-chain
  - ci-cd
  - credential-theft
  - breach
  - news
why_read: >-
  The article gives the timeline of both HashiCorp incidents, what has and has not been verified
  about release signing, and the interim advice for Terraform users.
rank: 10
interest_score: 7.3
depth_score: 5
novelty_score: 8
utility_score: 9
scored: true
model: claude-sonnet-5-5
---

HashiCorp has suspended its HCP Terraform cloud services after finding unauthorised access to the environment. It has not said when the attackers got in, whether customer data was accessed, or how many customers are affected. It says it will notify customers if their data is found to be impacted. Self-managed and on-premises deployments are not affected.

The incident follows a separate compromise disclosed two days earlier. Attackers took over two HashiCorp GitHub bot accounts and ran credential-stealing workflows across 12 repositories. Aikido found credentials stolen from at least six, including Vault, Packer and the AWS, Google Cloud and Azure Terraform providers. The loot reportedly included release keys, signing service credentials, GitHub tokens and cloud identity tokens.

HashiCorp has not confirmed whether the two breaches are linked, or whether stolen CI credentials were used against the cloud environment. It first detected malicious CI activity on December 5. Its investigation found no evidence that the Signore1 signing key was stolen, and no successful unauthorised signing between December 4 and 8.

The company has verified releases of Vault, Terraform, Packer, Boundary, Consul and Nomad, plus its maintained providers and Vault plugins. It advises customers to review logs, pin Terraform dependencies with lock files, use official distribution channels and pause automated upgrades while the investigation continues.
