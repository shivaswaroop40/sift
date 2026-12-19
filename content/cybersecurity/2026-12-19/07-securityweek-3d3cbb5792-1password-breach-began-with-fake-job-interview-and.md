---
id: 3d3cbb5792
title: 1Password breach began with fake job interview and malicious coding repo
original_title: Fake Job Interview Led to 1Password Data Breach
url: https://www.securityweek.com/fake-job-interview-led-to-1password-data-breach/
source: SecurityWeek
kind: news
section: incidents
date: "2026-12-19"
published_at: "2026-12-18T14:31:09.000Z"
authors:
  - Ionut Arghire
comments: null
tags:
  - 1password
  - social-engineering
  - github
  - supply-chain
  - data-breach
  - ai-assisted-attack
  - news
why_read: >-
  The original technical report details the full attack chain, the credential pivots, and the GitHub
  and device policy changes 1Password made in response.
rank: 7
interest_score: 7
depth_score: 6
novelty_score: 8
utility_score: 7
scored: true
model: glm-5.3
---

A threat actor posing as a recruiter from a large European fintech ran a fake live coding challenge with a 1Password developer. The repository the developer downloaded to a personal device on 14 November contained malicious code. Via an established SSH connection the attacker pivoted to the developer's corporate Linux device, stole a GitHub CLI OAuth token, and used it to access 1Password's internal GitHub organization.

On 19 November the attacker pushed malicious code, tagged it as a release, and triggered release automation that deployed a backend service to production. The compromised service downloaded a subset of rows from the users and file_references tables, staged them in the customer file-attachments bucket, and fetched them via the CDN using 24-hour TTL links. The bucket itself was never accessed directly. 1Password rolled back the service 24 minutes after deployment.

The breach relied on gaps practitioners will recognise. Deployment workflows were not gated like pull requests, so the attacker could tag unreviewed commits as releases. Repository-level secrets were accessible to workflows on any branch, letting the attacker print secrets to a run log and exfiltrate them in encoded form to evade GitHub's flagging. The GitHub CLI token worked from any network. 1Password now restricts tag changes under the release/ prefix to approved automation and mandates the full tooling stack on Linux devices that access sensitive resources.

Stolen data covers names, email addresses, SRP verifiers, and invitation and recovery tokens for a subset of users in the US environment. 1Password says vault data was not accessed and the stolen records cannot be used to enter accounts. It suspects AI assistance, citing attack speed, descriptive commit messages, a single IP address, and an OpenCode user agent on later sign-in attempts.
