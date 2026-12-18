---
id: 2179ac32ca
title: 1Password breach began with a fake recruiter and a stolen GitHub token
original_title: Technical analysis of the November 2026 security incident
url: https://1password.com/blog/security-incident-technical-analysis-nov-2026
source: Lobsters
kind: community
section: security
date: "2026-12-18"
published_at: "2026-12-17T17:29:52.000Z"
authors:
  - 1password.com via whymarrh
  - 1password.com via whymarrh
comments: https://lobste.rs/s/ww4um6/technical_analysis_november_2026
tags:
  - security
  - github-actions
  - supply-chain
  - incident-response
  - social-engineering
  - secrets
  - community
why_read: >-
  A 30-minute stage-by-stage walkthrough with API calls, timestamps and user agents, plus the
  containment that broke the chain.
rank: 11
interest_score: 6.7
depth_score: 7
novelty_score: 7
utility_score: 6
scored: true
model: glm-5.3
---

On November 17, 2026, a threat actor began using a stolen GitHub CLI OAuth token against 1Password's internal organisation, cloning the first repositories within nine minutes. On November 19 the same token was used to push malicious code that the release process deployed to a backend service, which the actor then used to download certain data. 1Password states vault contents and the keys protecting them were not downloaded.

The token came from a fraudulent recruitment. In early November a "recruiter" approached a 1Password developer on LinkedIn about a backend role at a large European fintech. On November 14 the developer downloaded a repository for a live coding challenge onto a personal computer, and that download carried the attacker's code. The actor pivoted through an established SSH connection to the developer's 1Password Linux device, which had only partial security tooling, and stole the developer's GitHub CLI OAuth token there.

The secret theft relied on ordinary CI plumbing. The attacker created a new branch, unprotected because branch protection covered only main and release branches, and replaced an existing workflow with a version that printed the workflow's secrets to the job log. They read repository rulesets first to learn which branches and tags were protected, keeping failed attempts out of logs. Tool-like user agents such as credential-audit/1.0 and dump-assessment suggest deliberate defence evasion. Any secret a workflow could see was one poisoned run from disclosure.

The actor also tested a hard-coded AWS service account key found in a stolen repository. It did not belong to the developer and could only list file names in one non-production bucket. 1Password has disabled the compromised GitHub account, revoked the token, removed the access the threat actor created, and engaged CrowdStrike to validate the investigation and containment.
