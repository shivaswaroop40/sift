---
id: b6f2668a71
title: 1Password to retire corporate Linux devices after fake recruiter breach
original_title: 1Password to ditch corporate Linux devices after bogus job interview led to breach
url: >-
  https://www.theregister.com/security/2026/12/18/1password-to-ditch-corporate-linux-devices-after-bogus-job-interview-led-to-breach/5317662
source: The Register
kind: news
section: security
date: "2026-12-19"
published_at: "2026-12-18T14:27:00.000Z"
authors:
  - Carly Page
comments: null
tags:
  - 1password
  - breach
  - postmortem
  - social-engineering
  - release-pipeline
  - endpoint-security
  - news
why_read: >-
  The postmortem details how a fake recruiter's coding exercise became production access, and which
  endpoint and release controls failed.
rank: 4
interest_score: 7.3
depth_score: 8
novelty_score: 7
utility_score: 7
scored: true
model: glm-5.3
---

1Password will retire Linux machines from its corporate fleet after a bogus recruiter's coding exercise led to stolen customer data and private source code. On November 14 a developer ran the malicious exercise on a personal computer. The attacker then used an existing SSH connection to reach the developer's corporate Linux device, which lacked the full mandatory security tooling, and took a GitHub authentication token.

Downloads of private repositories began on November 17, and two days later the intruder had their own code running in production. 1Password required review before merge, but code could be tagged for deployment without those checks, and repository-level secrets leaked through workflows on unreviewed branches. The code ran for 24 minutes before rollback, long enough to take customer names, email addresses, account metadata and tokens from recovery and invitation emails.

The company has not said how many customers were affected, though the stolen records came only from its US environment. It found no evidence that encrypted vaults were accessed, and says the stolen tokens alone cannot access accounts because recovery also needs an email confirmation code, now extended from six digits to ten alphanumeric characters. CrowdStrike is independently verifying the findings and remediation.

Until the Linux machines are retired they must run the full security tooling stack to reach sensitive resources. Inbound remote connections, previously banned only by policy, are now technically blocked, and access to publishing credentials is restricted. The fake-interview tactic matches North Korean campaigns such as Contagious Interview, though 1Password has not attributed the intrusion.
