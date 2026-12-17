---
id: d3caf40cfc
title: Redis attackers stole 8.4 MB of customer backups and exposed CI/CD secrets
original_title: Redis recovering after attackers creamed creds, boosted backups
url: >-
  https://www.theregister.com/security/2026/12/17/redis-recovering-after-attackers-creamed-creds-boosted-backups/5317186
source: The Register
kind: news
section: security
date: "2026-12-17"
published_at: "2026-12-17T03:56:04.000Z"
authors:
  - Simon Sharwood
comments: null
tags:
  - redis
  - github-actions
  - security
  - supply-chain
  - credentials
  - news
why_read: >-
  The original incident report gives the full timeline, the affected repositories and the exact
  steps to reconfigure installs from packages.redis.io.
rank: 12
interest_score: 6.3
depth_score: 6
novelty_score: 7
utility_score: 6
scored: true
model: glm-5.3
---

On 13 December attackers reached a service Redis uses to manage software test results, then read stored credentials with a compromised access key. The next day they ran unauthorised code through GitHub Actions on Redis build and test systems and added malicious workflows to internal repositories and nine public ones. The workflows dumped credentials into job logs and files on temporary branches. The attacker retrieved 8.4 MB of backup data from 26 entry-level Redis databases and read files in the storage used to distribute Redis Software.

The nine public repositories included the projects behind Redis Search, RedisJSON and Redis Time Series in Redis 8 and Redis Stack. Aikido says the workflows had access to every CI/CD secret in those repos, including AWS and EC2 keys, GitHub App private keys, a crates.io publish token and AI API keys. Redis has replaced its Open Source signing key, created separate APT signing keys, revoked the compromised tokens and is generating signatures in AWS KMS so private signing keys stay out of GitHub Actions.

Redis found no writes or deletions in the distribution storage and no tampering with its packages or container images, though it is still reviewing releases and says it is confident this did not become a supply chain attack. Aikido advises users to suspend automatic upgrades and stay pinned to versions released before 14 December. Anyone installing or updating from packages.redis.io must remove the old key and configure the replacement first. Redis has said nothing about who the attackers were or how the initial intrusion happened.
