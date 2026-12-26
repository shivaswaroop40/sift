---
id: 595637372b
title: Debian anacron backdoor discovered, traced to December 2025 bug fix
original_title: Anacron backdoor discovered in Debian
url: https://lwn.net/Articles/1116500/
source: LWN
kind: news
section: security
date: "2026-12-26"
published_at: "2026-12-25T17:18:31.000Z"
authors:
  - jzb
comments: null
tags:
  - debian
  - anacron
  - backdoor
  - supply-chain
  - security
  - news
why_read: >-
  The original has Schaezlein's announcement with the backdoor details, a Python script to test your
  own anacron, and community discussion of the patch's red flags.
rank: 1
interest_score: 8
depth_score: 7
novelty_score: 9
utility_score: 8
scored: true
model: glm-5.3
---

Charlie Schaezlein has reported a backdoor in anacron in Debian packages, affecting versions 2.3-46 through 2.3-53. The code entered in December 2025, disguised as a bug fix. His announcement includes details of the backdoor and a Python script that checks whether an installation is vulnerable. Ubuntu has an updated package, and a cleaned version has since landed in Debian Testing. No Debian security advisory is expected because no stable release is affected.

The compromised releases are Debian Testing and Ubuntu 26.10. Debian Stable and Ubuntu 26.04 are unaffected. The backdoor appears to be a local privilege escalation, which limits the damage. The patch came from a drive-by contributor signing as Henri P with a throwaway Gmail address, roughly eighteen months after the Jia Tan SSH backdoor was discovered. One commenter suspects a criminal group rather than a state actor, given the thin cover identity.

The patch itself carried review red flags. It arrived as a single large commit with many unrelated changes, two-letter global variable names, and large copy-pasted sections with no references. Commenters argue maintainers should reject contributions that are not structured for review, even when the change looks useful. A patch that is expensive to review per line is exactly where a backdoor hides.
