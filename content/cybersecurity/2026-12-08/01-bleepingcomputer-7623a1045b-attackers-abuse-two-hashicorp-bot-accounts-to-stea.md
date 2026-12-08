---
id: 7623a1045b
title: Attackers abuse two HashiCorp bot accounts to steal release-signing keys from GitHub
original_title: HashiCorp GitHub breach exposes keys used to publish software
url: >-
  https://www.bleepingcomputer.com/news/security/hashicorp-github-breach-exposes-keys-used-to-publish-software/
source: BleepingComputer
kind: news
section: cloud-and-supply-chain
date: "2026-12-08"
published_at: "2026-12-07T18:25:28.000Z"
authors:
  - Bill Toulas
comments: null
tags:
  - hashicorp
  - github-actions
  - supply-chain
  - terraform
  - credential-theft
  - code-signing
  - news
why_read: >-
  Read it for the attack mechanics, the list of exposed credentials, and Aikido's interim advice on
  pinning versions and pausing upgrades until HashiCorp confirms rotation.
rank: 1
interest_score: 8
depth_score: 7
novelty_score: 8
utility_score: 9
scored: true
model: claude-sonnet-5-5
---

On 5 December, two HashiCorp bot accounts, hc-github-team-secure-vault-core and hashibot-web, pushed branches to 12 repositories. The branches carried GitHub Actions workflows and Go tests that steal CI/CD secrets and cloud tokens. Aikido says credentials were exfiltrated from at least six repositories, including Vault, Packer, three Terraform providers and the developer portal.

The stolen material reportedly includes production and staging release keys, signing service credentials, an Artifactory token, a Terraform Registry sync token, several GitHub tokens and a Vercel API token. In principle these could be used to build, sign and distribute malicious releases, or to alter download links and install instructions on the developer site.

The attacker opened pull requests to trigger the payloads in test jobs, then deleted most branches and closed the pull requests. Secrets were sent to external servers and webhooks. Public job logs were also used for exfiltration, with secrets encoded in Base64 or hex to get past GitHub's secret masking.

Aikido found no malicious code in default branches, release branches, published releases or the production site. Signing credentials were stolen, though, so a validly signed future release cannot be trusted by default. HashiCorp and IBM had made no public statement at the time of writing.
