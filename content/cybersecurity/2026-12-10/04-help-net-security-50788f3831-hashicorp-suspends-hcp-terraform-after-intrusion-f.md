---
id: 50788f3831
title: HashiCorp suspends HCP Terraform after intrusion following CI credential theft
original_title: HCP Terraform breached, HashiCorp suspends service to contain intrusion
url: https://www.helpnetsecurity.com/2026/12/10/hashicorp-hcp-terraform-breach-service-suspended/
source: Help Net Security
kind: news
section: cloud-and-supply-chain
date: "2026-12-10"
published_at: "2026-12-10T13:32:38.000Z"
authors:
  - Sinisa Markovic
comments: null
tags:
  - hashicorp
  - terraform
  - supply-chain
  - ci-cd
  - credential-theft
  - incident
  - news
why_read: >-
  Read it for HashiCorp's indicators of compromise, the Aikido list of stolen credentials, and the
  precautionary guidance for teams that depend on Terraform and Vault.
rank: 4
interest_score: 8
depth_score: 6
novelty_score: 9
utility_score: 9
scored: true
model: claude-sonnet-5-5
---

HashiCorp has suspended HCP Terraform after unauthorised access to the service. This follows a December 7 disclosure of malicious activity in its CI systems, first spotted on December 5. The bulletin gives no restoration date, names no attacker and does not say what data was accessed. Affected customers will be notified.

Aikido Security says two HashiCorp GitHub bot accounts pushed secret-stealing code into 12 repositories on December 5. Credentials were taken from at least six, including Vault, Packer and the AWS, Google and Azure Terraform providers. Stolen items include release keys, Signore client credentials, GitHub tokens and a Vercel API token able to change download links.

HashiCorp says it found no evidence of compromise to published releases, and has verified Terraform providers and Vault plugins. It found no evidence its Signore1 signing key was exfiltrated, and no successful unauthorised signing between December 4 and 8. Self-managed products are not affected. These findings cover only the systems examined so far.

HashiCorp has not said whether the CI incident and the HCP Terraform intrusion are linked, how the attacker got in, or when the compromise began. It advises reviewing logs against its published indicators, pinning dependencies with lock files, using only official channels such as the Terraform Registry, and pausing automated upgrades.
