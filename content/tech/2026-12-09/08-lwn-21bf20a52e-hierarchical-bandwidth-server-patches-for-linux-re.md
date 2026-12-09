---
id: 21bf20a52e
title: Hierarchical bandwidth server patches for Linux realtime scheduling reach a seventh revision
original_title: "[$] More debate around the hierarchical bandwidth server"
url: https://lwn.net/Articles/1110599/
source: LWN
kind: news
section: systems
date: "2026-12-09"
published_at: "2026-12-09T14:53:50.000Z"
authors:
  - daroc
comments: null
tags:
  - linux-kernel
  - scheduling
  - realtime
  - lwn
  - deadline-scheduler
  - news
why_read: >-
  The full article should explain what the disagreements over the patch series are and whether the
  new server can replace the current realtime scheduling settings.
rank: 8
interest_score: 6.7
depth_score: 8
novelty_score: 6
utility_score: 6
scored: true
model: claude-sonnet-5-5
---

LWN reports on continued debate over the hierarchical constant bandwidth server, a patch series for the Linux kernel's realtime scheduler. Yuri Andriaccio posted it, and it includes work by Luca Abeni. It is now in its seventh revision.

The stated aim is to fix a long-standing problem. Linux has supported realtime scheduling since 1995, but configuring realtime processes correctly has been hard. The existing settings work, yet they can destabilise a system and add undue complexity to the scheduler code.

The source text is truncated after the opening paragraph. It does not say what the debate is about, who is objecting, or what changes the latest revision makes, so those details are not covered here.
