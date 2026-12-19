---
id: 13664ec6fe
title: IP fragmentation and RSS offer another route to Linux kernel TCP race CVE-2026-98432
original_title: Concurrency in the Linux IP stack using RSS and IP fragmentation
url: https://projectzero.google/2026/12/linux-ip-concurrency.html
source: Project Zero
kind: research
section: vulnerabilities
date: "2026-12-19"
published_at: "2026-12-18T08:00:00.000Z"
authors:
  - Jann Horn
comments: null
tags:
  - linux-kernel
  - race-condition
  - rss
  - ip-fragmentation
  - cve-2026-98432
  - research
why_read: >-
  The post walks through the RSS hashing rules, the bpftrace and hping3 commands to reproduce the
  queue split, and why MPTCP is not the only concurrency source.
rank: 3
interest_score: 7.3
depth_score: 8
novelty_score: 8
utility_score: 6
scored: true
model: glm-5.3
---

Project Zero describes a second route to the concurrent packet processing that triggers Linux kernel TCP race condition CVE-2026-98432, beyond the publicly discussed Multipath TCP method. NICs using Receive-Side Scaling hash each packet's 4-tuple to select a hardware queue, keeping one connection's packets ordered on a single CPU core. Fragmented IP packets break that rule. Later fragments carry no TCP header, and Microsoft's NDIS documentation requires the NIC to hash IP addresses only for any fragmented packet, including the first fragment that still has the TCP header.

A bpftrace probe on the target plus hping3 traffic from a second machine confirms the split. Normal TCP SYNs distribute across hardware queues by port, while fragmented packets all land on one queue regardless of port. The consequence is that packets belonging to a single TCP connection can be processed concurrently on different CPU cores without Multipath TCP, so the precondition for the race does not require MPTCP to be enabled.

The author deliberately avoids claiming practical exploitability. That likely depends on environmental factors and the process model of the targeted userspace TCP server, and the stated goal is to explain the mechanism well enough to encourage comprehensive remediation. RSS-driven concurrency has precedent in CVE-2019-8717, a remotely reachable macOS kernel race leading to a double-free, which the author could then only trigger with two attached network interfaces.

Anyone reproducing this should account for irqbalance. The daemon reassigns hardware queue IRQ affinities, which can make one 4-tuple appear on different cores over time and confuse the observation. /proc/interrupts shows which cores each queue's interrupts reach. The author's test NIC, a Broadcom BCM5762, exposes two receive queues with fixed affinities.
