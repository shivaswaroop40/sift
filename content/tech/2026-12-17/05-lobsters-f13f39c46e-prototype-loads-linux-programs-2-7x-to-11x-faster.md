---
id: f13f39c46e
title: Prototype loads Linux programs 2.7x to 11x faster with lazy kernel relocations
original_title: Faster Program Loading on Linux
url: https://arxiv.org/abs/2612.23814
source: Lobsters
kind: community
section: systems
date: "2026-12-17"
published_at: "2026-12-16T21:17:52.000Z"
authors:
  - arxiv.org via typesanitizer
  - arxiv.org via typesanitizer
comments: https://lobste.rs/s/csoobw/faster_program_loading_on_linux
tags:
  - linux
  - elf
  - dynamic-linking
  - startup-time
  - performance
  - community
why_read: >-
  The 14-page paper sets out the ELF extensions, the kernel relocation path and the per-program
  measurements.
rank: 5
interest_score: 7
depth_score: 8
novelty_score: 7
utility_score: 6
scored: true
model: glm-5.3
---

Rui Ueyama and Takahiro Shinagawa propose redistributing startup work across the linker, loader and kernel. The linker records which library defines each imported symbol, so the loader no longer searches for it. It stores relocations in a form the kernel can apply when a page is first touched. The remaining work, mapping files and resolving symbols, runs on multiple threads. In a prototype, twelve programs including FFmpeg, Clang and LibreOffice load 2.7x to 11x faster. FFmpeg reaches main in 20 ms instead of 104 ms.

Startup cost is not a disk problem. Some programs take 100 milliseconds or more to reach main even when all files sit in the page cache, because the loader builds the complete memory image serially before the program runs. For frequently invoked tools, that is pure overhead. The lazy relocation path also cuts private dirty memory by 26 to 76% for programs that return from main immediately.

The ELF changes are backwards compatible. Binaries from the new linker still load on unmodified Linux, though without the speedup. Unlike prelinking, the design works with ASLR. The numbers come from a prototype, not a production toolchain.
