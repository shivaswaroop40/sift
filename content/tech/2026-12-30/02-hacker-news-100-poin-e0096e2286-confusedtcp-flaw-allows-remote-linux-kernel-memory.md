---
id: e0096e2286
title: ConfusedTCP flaw allows remote Linux kernel memory corruption on default configs
original_title: "ConfusedTCP: Linux remote kernel memory corruption on default configuration"
url: https://www.openwall.com/lists/oss-security/2026/12/29/9
source: Hacker News (100+ points)
kind: community
section: security
date: "2026-12-30"
published_at: "2026-12-29T20:17:47.000Z"
authors:
  - agusnicco
comments: https://news.ycombinator.com/item?id=51109304
tags:
  - linux-kernel
  - security
  - tcp
  - ipv6
  - memory-corruption
  - community
why_read: >-
  The original spells out all three attack paths, the lab RCE chain, and copy-paste iptables and
  sysctl mitigations.
rank: 2
interest_score: 8.7
depth_score: 8
novelty_score: 9
utility_score: 9
scored: true
model: glm-5.3
---

A post to oss-security discloses CVE-2026-157840, ConfusedTCP, a type confusion in the Linux TCP/IP stack. The IPv4 ICMP error handler does not check whether the socket it finds is an IPv6 socket. A forged "fragmentation needed" error quoting 127.0.0.6, the placeholder stored in the IPv4 fields of IPv6 connections, makes it save an IPv4 route into an IPv6 socket. On the next send, the IPv6 code reads that route as the larger IPv6 structure and follows an out-of-bounds pointer to a per-CPU statistics counter. The increment corrupts kernel memory.

The flaw is remotely reachable on default configuration against any server supporting both IPv4 and IPv6. Memory corruption became possible in v3.6, released in 2012, so long-lived kernels are exposed. Fixes exist in v7.4 and stable releases 7.3.11 and 6.18.71, but not for 6.12, 6.6 or 6.1 as of 2026-12-29. On a 4 vCPU VM running nginx on Ubuntu 24.04, the SYN cookie attack needed 48 minutes to guess a cookie and panic the kernel.

The SYN cookie route needs 2^29 guesses, about 40 GB of traffic. The hash collision route needs 2^32 attempts, about 1.2 TB. L2TP tunnels over UDP/IPv6 created without a peer port are deterministic and need no guessing. Remote code execution was shown only in a lab, with KASLR disabled and a hash collision supplied for free. It took 80 minutes to overwrite core_pattern so the kernel runs an attacker-chosen command as root on the next core dump. The bug itself provides no way past KASLR.

The iptables mitigation drops ICMPv4 destination-unreachable errors quoting 127.0.0.6, which no legitimate client sends. It does not cover the L2TP case. Setting net.ipv4.ip_no_pmtu_disc=2 blocks all three attacks but disables IPv4 path MTU discovery, which can hang some connections. Both apply per network namespace, so containers with their own reachable IPv4 address need them too. Neither survives a reboot.
