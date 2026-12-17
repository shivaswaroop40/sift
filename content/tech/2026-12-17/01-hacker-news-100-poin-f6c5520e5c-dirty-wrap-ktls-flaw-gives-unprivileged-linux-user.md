---
id: f6c5520e5c
title: Dirty Wrap kTLS flaw gives unprivileged Linux users root on kernels since 2018
original_title: Linux privilege escalation on every kernel from v4.20
url: https://seclists.org/oss-sec/2026/q4/1214
source: Hacker News (100+ points)
kind: community
section: security
date: "2026-12-17"
published_at: "2026-12-17T00:04:32.000Z"
authors:
  - MarcScott
comments: https://news.ycombinator.com/item?id=50928210
tags:
  - linux
  - kernel
  - security
  - privilege-escalation
  - ktls
  - containers
  - community
why_read: >-
  The original gives the full bug analysis, the tested exploit cases, the fix commits and a
  mitigation that works where blacklisting fails.
rank: 1
interest_score: 8.3
depth_score: 7
novelty_score: 9
utility_score: 9
scored: true
model: glm-5.3
---

CVE-2026-145930, named Dirty Wrap, is a flaw in kTLS that lets any unprivileged user reach root by overwriting the page cache of any file they can read. It affects every kernel from v4.20, released in December 2018, to v7.4-rc6. The exploit was confirmed on six major distros with default configurations. Fixes shipped on 2026-12-14 in stable releases 6.1.195, 6.6.165, 6.12.122, 6.18.68 and 7.3.9.

Containers do not help. Ubuntu 22.04, 24.04 and SLES 16.1 on AWS load the tls module at boot or login, so the bug is reachable from inside containers, giving host root at most and lateral movement between containers at least. Version ranges also mislead. RHEL 8.10 ships a 4.18 kernel with the vulnerable code backported, and the exploit works on it.

The mechanism is a ring of memory pieces per kTLS record. splice() adds pages without copying, and those pages can be the page cache of a file the caller can only read. A cursor left by the previous send() is the only thing keeping send() out of the spliced pages, and nothing validates it. Align send() memory to the end of the last entry and the copy wraps around the ring into the file's page cache.

The exploit overwrites the page cache of /bin/su. It is deterministic on mainline v6.5 and later, and a race winnable in a second before that. Until a fixed kernel is installed, block the module with an install tls /bin/false line in modprobe.d and remove it with modprobe -r bonding tls. Blacklisting tls is not enough, and user namespace restrictions fail where the distro loads tls itself.
