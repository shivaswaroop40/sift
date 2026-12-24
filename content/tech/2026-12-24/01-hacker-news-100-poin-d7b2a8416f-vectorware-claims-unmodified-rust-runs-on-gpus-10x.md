---
id: d7b2a8416f
title: VectorWare claims unmodified Rust runs on GPUs, 10x faster in one Mandelbrot test
original_title: Beating optimized CUDA with ordinary Rust
url: https://www.vectorware.com/blog/beating-cuda-with-ordinary-rust/
source: Hacker News (100+ points)
kind: community
section: systems
date: "2026-12-24"
published_at: "2026-12-23T16:29:20.000Z"
authors:
  - solaarphunk
comments: https://news.ycombinator.com/item?id=51025260
tags:
  - rust
  - gpu
  - simd
  - cuda
  - vectorware
  - benchmarks
  - community
why_read: >-
  The original spells out the thread-to-warp and SIMD-lane mapping and includes the full unmodified
  Mandelbrot program behind the 10x figure.
rank: 1
interest_score: 7.7
depth_score: 7
novelty_score: 8
utility_score: 8
scored: true
model: glm-5.3
---

VectorWare, a startup building what it calls GPU-native software, says it has ported Rust's standard library, async/await, threads and SIMD to the GPU. Each std::thread runs on a warp, and each SIMD lane maps to one of a warp's 32 lanes. The company reports that unmodified Rust programs run this way. On an NVIDIA DGX Spark, a Mandelbrot program using std::thread and portable SIMD ran about 10 times faster on the GPU than on the CPU.

The mapping is the pitch. If each thread is a warp and each SIMD lane is a warp lane, the usual CPU advice carries over. More threads keep more warps busy, vector code keeps every lane active, and contention and data locality cost the same as on a CPU. Libraries tuned for CPUs would then avoid a from-scratch CUDA rewrite, and Rust's compile-time data race checks would cover GPU code as well.

The evidence is thin. This is a vendor blog with no independent benchmarks, and the 10x figure comes from one program, a Mandelbrot renderer that splits rows across threads and computes 32 pixels at once. The post concedes that some unmodified code runs slower. The blake3 crate builds for the GPU and produces correct hashes but runs slower, and the excerpt cuts off before the explanation. The Hacker News title promises a win over optimised CUDA. The text shown contains no such comparison.
