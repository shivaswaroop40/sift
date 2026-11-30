---
id: 0e1b82f27f
title: CDN77 traces nginx download slowdowns to cgroup memory pressure shrinking the TCP receive window
original_title: Uncovering Hidden TCP Throttling in the Linux Kernel
url: https://www.cdn77.com/blog/debugging-nginx-linux-contribution
source: Lobsters
kind: community
section: systems
date: "2026-11-30"
published_at: "2026-11-30T15:52:24.000Z"
authors:
  - cdn77.com via untitaker
  - cdn77.com via untitaker
comments: https://lobste.rs/s/5tvkbt/uncovering_hidden_tcp_throttling_linux
tags:
  - linux-kernel
  - tcp
  - cgroups
  - nginx
  - bpftrace
  - debugging
  - community
why_read: >-
  You get a worked example of narrowing a kernel-level fault with bpftrace and kprobes, plus a
  cgroup behaviour that can throttle TCP without any visible counter moving.
rank: 1
interest_score: 7.3
depth_score: 7
novelty_score: 7
utility_score: 8
scored: true
model: claude-sonnet-5-5
---

CDN77 chased intermittent slow downloads on edge servers. Speeds collapsed for some connections, stayed low for hours, then recovered unaided. Only nginx cache-miss fetches were affected, and curl on the same host was fine. Config, sysctls and kernel versions matched healthy servers. A reboot cured it for a while.

Syscall tracing showed nginx was reading as fast as it could. A bpftrace kprobe on tcp_rcv_established then showed rcv_ssthresh pinned at four times the advertised MSS. That value is written only by tcp_adjust_rcv_ssthresh(), reached when tcp_under_memory_pressure() returns true, even though the SNMP pressure counters read zero.

The cause is that the TCP check also asks whether the socket's cgroup is under memory pressure. This applies whenever the memory controller is loaded, which systemd does for each service by default. CDN77 set no memory limits. The flag is per cgroup, not per socket, so one reclaim shortfall can throttle the whole service.

The source text is cut off before the fix and the full mechanism. Any account of how the flag gets set and cleared, or what CDN77 contributed upstream, is not covered here.
