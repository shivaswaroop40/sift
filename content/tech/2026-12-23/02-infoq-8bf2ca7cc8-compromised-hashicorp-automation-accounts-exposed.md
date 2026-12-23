---
id: 8bf2ca7cc8
title: Compromised HashiCorp automation accounts exposed signing keys across twelve repositories
original_title: HashiCorp Suspends HCP Terraform After CI Credential Theft
url: >-
  https://www.infoq.com/news/2026/12/hashicorp-ci-credential-theft/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: InfoQ
kind: news
section: security
date: "2026-12-23"
published_at: "2026-12-23T09:00:00.000Z"
authors:
  - Matt Saunders
comments: null
tags:
  - hashicorp
  - terraform
  - supply-chain
  - github-actions
  - ci-cd
  - news
why_read: >-
  You get the attack timeline, the inventory of stolen credentials, Aikido's mitigation advice and
  the details of HashiCorp's criticised outage communications.
rank: 2
interest_score: 7.3
depth_score: 6
novelty_score: 8
utility_score: 8
scored: true
model: glm-5.3
---

Two compromised HashiCorp automation accounts pushed credential-stealing GitHub Actions workflows and Go tests across twelve repositories behind Terraform, Vault, Packer and Consul, starting at 13:59 UTC on 5 December. Aikido Security, which published the research on 7 December, says the exposed material appears to include production and staging release keys, Signore signing-service credentials, an Artifactory token, a Terraform Registry sync token, GitHub tokens and a Vercel API token. No malicious code has been found in any published release.

Terraform verifies release signatures and lock-file checksums on install, so versions already in use remain protected. But signing credentials were among the stolen material, so a valid signature on a future release is not sufficient proof of integrity on its own. Aikido recommends pinning exact versions, committing lock files, holding automatic upgrades and verifying new releases through HashiCorp's normal channels until rotation is confirmed complete.

The workflows ran on branches the attacker pushed, scoped away from default branches, yet still reached repository secrets. Where they fell short, the accounts opened pull requests so the repositories' own test jobs ran the payload. Results left the runners by five routes, including encoded copies in public job logs that GitHub does not mask. SafeDep confirmed secrets reached attacker-controlled servers from four repositories. A Google provider job also wrote release and signing credentials into downloadable artifacts, now expired, so collection can be neither confirmed nor ruled out.

HashiCorp confirmed the breach in bulletin HCSEC-2026-64, restricted new releases and began rotating credentials, and said there was no evidence the Signore key was exfiltrated or any unauthorised signing between 4 and 8 December. On 9 December it suspended HCP Terraform after reporting unauthorised access, restoring the service on 15 December. It has not said how the attackers got in or whether the two incidents are connected. A Medium analysis found the status page went 52 hours without an update after promising regular ones.
