---
id: 09cef22f3e
title: >-
  Attackers allegedly stole HashiCorp release-signing credentials through two hijacked GitHub bot
  accounts
original_title: HashiCorp's keys to the kingdom allegedly nicked in GitHub raid
url: >-
  https://www.theregister.com/security/2026/12/07/hashicorps-keys-to-the-kingdom-allegedly-nicked-in-github-raid/5314969
source: The Register
kind: news
section: security
date: "2026-12-07"
published_at: "2026-12-07T14:45:00.000Z"
authors:
  - Carly Page
comments: null
tags:
  - hashicorp
  - terraform
  - vault
  - supply-chain
  - github-actions
  - code-signing
  - news
why_read: >-
  The original sets out the attack mechanism and Aikido's specific advice on pinning versions and
  verifying install commands while HashiCorp has yet to confirm remediation.
rank: 1
interest_score: 8
depth_score: 6
novelty_score: 9
utility_score: 9
scored: true
model: claude-sonnet-5-5
---

Aikido researchers say two HashiCorp bot accounts were used on 5 December to push malicious GitHub Actions workflows to a dozen repositories. The workflows posed as routine jobs, such as documentation checks, and stole CI/CD secrets. Credential theft was seen in at least six repositories, including Vault, Packer and the Terraform providers for AWS, Google Cloud and Azure.

The stolen material allegedly includes production release keys, credentials for the Signore signing service, tokens for publishing artifacts and Terraform Registry provider releases, and a Vercel API token. Some secrets appeared in public job logs because the attackers encoded values before printing them, which defeated GitHub's masking. It is unclear how the bot accounts were obtained.

Terraform checks signatures when installing providers, but that check means little if someone else holds the signing keys. Aikido advises pinning known-good versions, pausing upgrades to affected projects until HashiCorp confirms rotation, and checking install commands on the developer site against another source.

There is a caveat. Aikido found no malicious code on a default branch, release branch, release or production deploy of the developer site, and attempts on HashiCorp's internal CI Vault failed. HashiCorp had not responded to The Register on the extent of the compromise or revocation.
