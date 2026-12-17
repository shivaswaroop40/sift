---
id: d10ddd42dc
title: Redis confirms attacker took 8.4 MB of backups from 26 customer databases
original_title: "Redis confirms breach: 8.4 MB of backups from 26 customer databases taken"
url: https://redis.io/blog/security-incident-redis-development-systems-122026/
source: Hacker News (100+ points)
kind: community
section: security
date: "2026-12-17"
published_at: "2026-12-16T18:45:47.000Z"
authors:
  - wondersky
comments: https://news.ycombinator.com/item?id=50923985
tags:
  - redis
  - security
  - supply-chain
  - github-actions
  - signing-keys
  - breach
  - community
why_read: >-
  The original post gives the full incident timeline, the affected repositories, and the exact steps
  to replace APT and RPM signing keys.
rank: 7
interest_score: 7
depth_score: 6
novelty_score: 8
utility_score: 7
scored: true
model: glm-5.3
---

Redis has confirmed a breach of its development systems. On December 13 an attacker gained access to a service that manages software test results and used a compromised access key to read stored credentials. On December 14 they used compromised GitHub tokens to add malicious workflows to public and internal repositories. The workflows ran in internal repositories and exposed a limited number of credentials. The attacker also retrieved 8.4 MB of backup data from 26 databases on the entry-level tier for third-party services.

The incident reached Redis build and test systems and the storage used to distribute Redis Software. Redis found no writes or deletions in the distribution storage audit records, and no confirmed tampering of packages or container images in the Docker Hub activity reviewed through December 15. None of the official client libraries were affected. The release review continues, so anyone who installed or updated Redis Software on or after December 14 should follow the guidance.

Redis replaced its Open Source signing key and created separate keys for APT and RPM, with signatures generated in AWS KMS so private keys stay out of GitHub Actions. It re-signed the APT repository metadata and RPM packages at packages.redis.io. Anyone installing from that repository must remove the old key and configure the replacement before the next install or update.

The data exposure was limited to the entry-level tier. Malicious workflow files appeared in nine public repositories, including those providing Redis Search, RedisJSON and Redis Time Series. Redis disabled GitHub Actions across 208 repositories in its incident inventory and replaced three GitHub App keys used for releases. Verification of the Redis Cloud Terraform provider version 2.21.0 against its source and build records is still pending.
