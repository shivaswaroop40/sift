---
id: 39e02034f0
title: Josef Bacik proposes limits on capabilities passed with file descriptors
original_title: "[$] File descriptors with strings attached"
url: https://lwn.net/Articles/1114754/
source: LWN
kind: news
section: systems
date: "2026-12-29"
published_at: "2026-12-28T16:15:06.000Z"
authors:
  - corbet
comments: null
tags:
  - file-descriptors
  - linux-kernel
  - security
  - ipc
  - news
why_read: >-
  You will get the details of Bacik's proposal for limiting what a recipient can do with a passed
  file descriptor.
rank: 2
interest_score: 7.3
depth_score: 8
novelty_score: 8
utility_score: 6
scored: true
model: glm-5.3
---

A file descriptor grants its holder more than the read or write access it was opened with. The holder can reopen the underlying file with different access modes, issue ioctl() calls, rebind sockets, and take further actions. When a descriptor is passed from one process to another, the creator may not trust the recipient with all of those capabilities. Josef Bacik has put together a proposal aimed at that gap.

This matters to anyone who passes descriptors between processes, whether for sandboxing, service handoff, or plumbing between trusted and less trusted components. Today the recipient inherits every capability the descriptor carries, including ones the sender never meant to grant. A way to narrow that set would let a process hand out limited access to a file or socket without handing over the descriptor's full power.

The available text stops before the mechanism itself. There is no detail on which operations would be restricted, how the restriction would be expressed, or how the kernel community has reacted. Those specifics will decide whether the idea is practical, so treat this as an early signal of a direction rather than a finished design.
