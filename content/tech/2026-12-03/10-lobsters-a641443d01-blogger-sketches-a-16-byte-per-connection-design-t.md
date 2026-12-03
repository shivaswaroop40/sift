---
id: a641443d01
title: Blogger sketches a 16-byte-per-connection design to hold one billion TCP connections on a laptop
original_title: Solving the 1 Billion Concurrent Connections (C1B) Problem On My Laptop
url: >-
  https://kyle.cascade.family/posts/solving-the-1-billion-concurrent-connections-c1b-problem-on-my-laptop/
source: Lobsters
kind: community
section: systems
date: "2026-12-03"
published_at: "2026-12-03T03:49:09.000Z"
authors:
  - kyle.cascade.family via coxley
  - kyle.cascade.family via coxley
comments: https://lobste.rs/s/cytisv/solving_1_billion_concurrent
tags:
  - tcp
  - networking
  - c10m
  - linux-kernel
  - hash-tables
  - memory
  - community
why_read: >-
  You get the per-connection kernel memory breakdown and a worked example of storing connection keys
  by bucket position, which is a neat memory-saving trick even if the full design is unproven.
rank: 10
interest_score: 6.3
depth_score: 7
novelty_score: 6
utility_score: 6
scored: true
model: claude-sonnet-5-5
---

Kyle Cascade sets out to hold one billion concurrent TCP connections on a 16 GB laptop with a 1 GbE NIC. He measured about 4 KB of kernel memory per idle connection on Linux 6.8, from 50,000 test sockets. At that rate a billion connections needs roughly 4 TB, 250 times his RAM.

The budget is 16 bytes per connection. Bare TCP state (client IPv4 address, port, and two sequence numbers) takes 14 bytes. He proposes bypassing the kernel with a custom TCP/IP stack, and dropping timers, window scaling and TCP options.

To save space on the address, he uses one large hash table. A keyed, reversible shuffle scrambles the 48-bit address and port. The top 26 bits pick the bucket and are never stored. Only a 22-bit remainder and a 1-bit tag go to memory, about 23 bits per record.

The extract cuts off before the rest of the design. The claim that the problem is solved is not shown here, and the post does not yet show how the stack copes with the dropped TCP features.
