---
id: 97c11fbf71
title: Linux 5.15 and 5.10 reach end of life with over 2,200 unfixed CVEs each
original_title: Final 5.x stable kernels
url: https://lwn.net/Articles/1110634/
source: LWN
kind: news
section: systems
date: "2026-12-01"
published_at: "2026-12-01T13:25:49.000Z"
authors:
  - jzb
comments: null
tags:
  - linux-kernel
  - end-of-life
  - cve
  - security
  - stable-kernels
  - news
why_read: >-
  The short announcement gives the raw CVE counts, and the comments set out the argument over
  whether those counts measure real risk or CNA noise.
rank: 9
interest_score: 6.7
depth_score: 6
novelty_score: 7
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

Greg Kroah-Hartman has released 5.15.227 and 5.10.276, the final updates for those stable series. Both are now end of life. He urged users to move to a newer kernel and gave counts of unfixed CVEs in the last releases: 2,366 for 5.10.276 and 2,264 for 5.15.227. He said the numbers will only grow.

Commenters disputed what the counts mean. One argued that a single exploitable CVE is enough to make a system insecure, so the total matters little. Others said most kernel CVEs need specific modules, local access or root, and do not apply to many deployments. One called the kernel CNA's assignment policy a firehose of noise.

Enterprise vendors such as Red Hat, Oracle and SUSE keep older kernels alive for customers, and one commenter said many organisations find that cheaper than migrating legacy systems. That depends on the vendor triaging which CVEs actually matter, a point the discussion raised but did not settle.
