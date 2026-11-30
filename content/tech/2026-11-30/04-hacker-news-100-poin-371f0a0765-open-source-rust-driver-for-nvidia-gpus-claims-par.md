---
id: 371f0a0765
title: Open-source Rust driver for Nvidia GPUs claims parity with proprietary driver on V100s
original_title: Nvdriver is a clean-room, open-source Rust Linux kernel driver for Nvidia GPUs
url: https://github.com/QuixiAI/nvdriver
source: Hacker News (100+ points)
kind: community
section: systems
date: "2026-11-30"
published_at: "2026-11-30T12:24:47.000Z"
authors:
  - rreyes1979
comments: https://news.ycombinator.com/item?id=50698903
tags:
  - nvidia
  - rust
  - linux-kernel
  - gpu
  - cuda
  - open-source
  - community
why_read: >-
  The README lists the exact module parameters, the V100 clock-unlock mechanism and the full
  benchmark tables, so you can judge how far the parity claims go.
rank: 4
interest_score: 6.7
depth_score: 6
novelty_score: 8
utility_score: 6
scored: true
model: claude-sonnet-5-5
---

Nvdriver is a clean-room, no_std Rust Linux kernel driver for Nvidia GPUs. It is meant to replace Nvidia's proprietary kernel driver and run unmodified userspace such as CUDA, PyTorch, NCCL and nvidia-smi, plus the stock uvm, modeset and drm modules. It supports Maxwell through Rubin parts, on x86_64 and ARM64.

The project says it drops several software restrictions. These include PCIe and BAR1 peer-to-peer on consumer cards, default Resizable BAR, GPUDirect RDMA, unrestricted NVENC sessions, a runtime ECC toggle and vGPU without licensing timers. On Tesla V100s it raises HBM2 clocks from 877.5 MHz to 1107 MHz, which it says gives 26% more memory bandwidth.

Physical testing is narrow. The authors ran 8× V100-SXM2-32GB against Nvidia 580.178.04. They report 77/77 CUDA parity checks, 59.71 GB/s NCCL AllReduce bus bandwidth, and suspend/resume and Xid 31 recovery. Gains elsewhere are smaller: +9.7% FP16 GEMM, +1.3% FP32 GEMM, +12.3% llama.cpp prompt eval. Most of the gain tracks the memory overclock.

Other architectures are not verified on silicon. Maxwell and Pascal HALs are checked offline in the Unicorn emulator. Turing to Rubin paths are checked offline too, and the README says they await physical testing. All figures are the authors' own and the excerpt is truncated.
