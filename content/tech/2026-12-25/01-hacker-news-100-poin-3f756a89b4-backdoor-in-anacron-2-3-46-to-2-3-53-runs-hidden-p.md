---
id: 3f756a89b4
title: Backdoor in anacron 2.3-46 to 2.3-53 runs hidden payload as root
original_title: Backdoor in upstream anacron since Dec 2025
url: https://www.openwall.com/lists/oss-security/2026/12/24/12
source: Hacker News (100+ points)
kind: community
section: security
date: "2026-12-25"
published_at: "2026-12-24T19:48:05.000Z"
authors:
  - amlweems
comments: https://news.ycombinator.com/item?id=51041924
tags:
  - anacron
  - backdoor
  - supply-chain
  - debian
  - security
  - community
why_read: >-
  The original gives the exact code paths, the trigger script and the commit hash so you can check
  your own anacron.
rank: 1
interest_score: 8
depth_score: 7
novelty_score: 9
utility_score: 8
scored: true
model: glm-5.3
---

Google Security found a backdoor in upstream anacron during an audit of Debian packages. It affects versions 2.3-46 through 2.3-53 and has been in place since December 2025. The code landed in a commit that claimed to fix Debian bug 1120956. That bug was reported by the same person who wrote the commit. The fix added hash checking for anacron files, and the backdoor hides inside that new code.

The backdoor watches for a file named /tmp/anacron-XXXXXXX of exactly 4KB. If the file's SHA256 matches a hash base64-encoded inside an error message string in readtab.c, anacron builds a mailer command from the file contents and execs it as root. Changes in main.c keep the hidden job out of anacron's log output. Only one payload works, matching d7f2db3b224f3a5fe4365534d3c64bbf893f5329beabd698d3c65fb93964d01d.

This is a supply-chain compromise of a package that runs as root. The malicious code was merged as a bug fix, and the trigger is specific enough that ordinary testing would miss it. Google confirmed the mechanism by swapping the embedded hash for one of their own and watching anacron run their payload as root. The real payload is unknown. Google presumes it is a stager for further code. Debian security was notified on 23 December 2026.
