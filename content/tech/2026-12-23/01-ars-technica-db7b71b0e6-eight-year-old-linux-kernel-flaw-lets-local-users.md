---
id: db7b71b0e6
title: Eight-year-old Linux kernel flaw lets local users gain root via kTLS page cache writes
original_title: An 8-year-old Linux kernel flaw gives attackers root access
url: >-
  https://arstechnica.com/gadgets/2026/12/dirty-wrap-is-the-latest-in-a-string-of-linux-kernel-vulnerabilities/
source: Ars Technica
kind: news
section: security
date: "2026-12-23"
published_at: "2026-12-22T20:30:45.000Z"
authors:
  - Nick Indge
comments: >-
  https://arstechnica.com/gadgets/2026/12/dirty-wrap-is-the-latest-in-a-string-of-linux-kernel-vulnerabilities/#comments
tags:
  - linux-kernel
  - security
  - ktls
  - docker
  - cve
  - page-cache
  - news
why_read: >-
  The original details the kTLS page cache mechanism, the Docker escape demonstration, the
  disclosure timeline, and which distros still lack patches.
rank: 1
interest_score: 7.3
depth_score: 6
novelty_score: 8
utility_score: 8
scored: true
model: glm-5.3
---

Researchers have disclosed an eight-year-old Linux kernel flaw that lets an unprivileged local user gain root within seconds. Dirty Wrap, tracked as CVE-2026-145930 with a CVSS score of 7.8, entered the kernel in version 4.20 on December 23, 2018. Upstream stable patches landed on December 14 and the public disclosure followed two days later.

The bug sits between kTLS and the page cache. kTLS hands encryption work to the kernel and can reference cached file contents directly instead of recopying data in memory. A coding error lets an unprivileged user alter the cached contents of a file it opened read-only. The file on disk stays unchanged, so on-disk integrity checks miss the tampering.

The practical impact is container escape. Researcher Juan Agustin Niccolini used the flaw to escape a default Docker container, with no mounts and no added capabilities, to root on hosts running Ubuntu 22.04 and 24.04. The host must have the vulnerable kTLS module loaded. The exploit needs an existing local foothold, so it is not a standalone remote attack. Mitigations for the related Copy Fail and Dirty Frag bugs do not protect against it.

Debian and AlmaLinux have shipped patched kernels, but many Ubuntu installs remain vulnerable at the time of writing. The fix adds eleven lines to one function in net/tls/tls_sw.c. Niccolini found the bug through an LLM-based audit of kTLS, a module present in every one of the six major distros he surveyed. He notes that standard fuzzing cannot flag this class of bug because the write lands in valid memory.
