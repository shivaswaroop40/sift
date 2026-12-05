---
id: "0859510163"
title: Linux kernel developers take a first step towards removing scatterlists from DMA code
original_title: "[$] A step toward scatterlist removal"
url: https://lwn.net/Articles/1111121/
source: LWN
kind: news
section: systems
date: "2026-12-05"
published_at: "2026-12-04T14:51:46.000Z"
authors:
  - corbet
comments: null
tags:
  - linux-kernel
  - dma
  - scatterlist
  - lwn
  - news
why_read: >-
  The full article, which is behind LWN's subscriber paywall, should explain what the first step is
  and why scatterlists have aged badly. This summary cannot.
rank: 7
interest_score: 6.7
depth_score: 8
novelty_score: 6
utility_score: 6
scored: true
model: claude-sonnet-5-5
---

LWN reports on work in the Linux kernel to move away from the scatterlist. This is one of the oldest pieces of the DMA infrastructure. It describes an I/O transfer in the address spaces seen by both the CPU and the device.

The source text is truncated after the opening paragraph. It says scatterlists have been showing their age for some time. It does not describe the proposed replacement, the patches, or how far the change goes.
