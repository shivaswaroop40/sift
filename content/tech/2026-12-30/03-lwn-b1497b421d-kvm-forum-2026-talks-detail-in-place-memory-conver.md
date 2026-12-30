---
id: b1497b421d
title: KVM Forum 2026 talks detail in-place memory conversion for confidential VMs
original_title: "[$] In-place memory conversion for confidential VMs"
url: https://lwn.net/Articles/1113887/
source: LWN
kind: news
section: infrastructure
date: "2026-12-30"
published_at: "2026-12-29T14:20:37.000Z"
authors:
  - jzb
comments: null
tags:
  - kvm
  - confidential-computing
  - qemu
  - kernel
  - memory
  - news
why_read: >-
  You get the two KVM Forum talks' detail on in-place conversion between private and shared pages,
  the state-tracking mechanisms, and the kernel and QEMU work still outstanding.
rank: 3
interest_score: 7.3
depth_score: 8
novelty_score: 8
utility_score: 6
scored: true
model: glm-5.3
---

Confidential computing, the use of hardware to keep VM memory private from the host, accounted for about a fifth of talks at KVM Forum 2026. Two back-to-back presentations there covered in-place conversion of memory pages between private and shared states for confidential VMs, plus the mechanisms for tracking that state.

Private pages are kept hidden from the host by hardware. Moving pages between that state and a shared one in place, and tracking which state each page is in, is core machinery for confidential VMs. The article also sets out the kernel and QEMU work that remains, which indicates the design is not yet settled.

The full article is subscriber-only on LWN, and the text here is only its introduction. It names no specific tracking mechanism and lists no individual kernel or QEMU change. The concrete design detail sits in the complete piece, which is worth knowing before clicking through.
