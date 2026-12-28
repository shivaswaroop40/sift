---
id: 3033d5cde4
title: Google finds root backdoor hidden in Debian anacron package
original_title: Backdoor in Debian Linux
url: https://www.schneier.com/blog/archives/2026/12/backdoor-in-debian-linux.html
source: Schneier on Security
kind: blog
section: cloud-and-supply-chain
date: "2026-12-28"
published_at: "2026-12-28T12:03:41.000Z"
authors:
  - Bruce Schneier
comments: null
tags:
  - backdoors
  - debian
  - anacron
  - supply-chain
  - linux
  - blog
why_read: >-
  The original gives the affected version range, the commit and bug report links, and the hash-gated
  payload mechanism.
rank: 2
interest_score: 8
depth_score: 7
novelty_score: 9
utility_score: 8
scored: true
model: glm-5.3
---

Google found a backdoor in the Debian anacron package during an audit of Debian packages. Affected versions are 2.3-46 through 2.3-53. The backdoor lets an attacker run a 4KB payload as root, provided it matches a specific sha256 hash. The payload itself is unknown. Google presumes it is a stager that runs additional code.

The backdoor was inserted through a commit that fixed bug 1120956, a bug reported by the same person who wrote the commit. The fix added support for checking the hashes of anacron files, and the backdoor was hidden inside that new code. A year passed between insertion and discovery.

For defenders, this is a supply-chain compromise with a root-level payoff. Hosts running anacron 2.3-46 through 2.3-53 from Debian should be treated as exposed to root code execution. The technique is notable because the malicious logic arrived as a security feature, hash verification, which reviewers are inclined to trust.
