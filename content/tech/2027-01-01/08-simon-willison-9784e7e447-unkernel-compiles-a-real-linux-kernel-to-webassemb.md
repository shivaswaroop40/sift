---
id: 9784e7e447
title: unkernel compiles a real Linux kernel to WebAssembly, skipping full hardware emulation
original_title: unkernel
url: https://simonwillison.net/2026/Dec/31/unkernel/
source: Simon Willison
kind: blog
section: systems
date: "2027-01-01"
published_at: "2026-12-31T23:47:39.000Z"
authors: []
comments: null
tags:
  - webassembly
  - linux
  - sandboxing
  - rust
  - cloudflare
  - blog
why_read: >-
  Willison's post carries the uv one-liner that boots a Linux 7.3 micro-VM locally, plus links to
  unkernel and its Rust bindings.
rank: 8
interest_score: 6
depth_score: 5
novelty_score: 7
utility_score: 6
scored: true
model: glm-5.3
---

unkernel is a new project from Pooya Parsa, creator of Nitro, H3 and UnJS. It describes itself as a real Linux kernel compiled to WebAssembly. Unlike v86, which emulates an entire computer, unkernel has syscalls handled directly by the kernel running as native WASM, which makes it smaller and faster. It launched in November and is already drawing a flurry of activity.

The practical route for engineers is unkernel-rs, a Rust and Python package that runs Linux 7.x micro-VMs on Wasmtime. A single uv one-liner boots a VM that reports itself as Linux 7.3.4 on aarch64. Willison notes it works well in a browser but sees server-side code sandboxing as the more interesting application.

There is already one deployment pattern worth watching. Steve Faulkner's computerplease uses unkernel to run extremely cheap full Linux machines inside Cloudflare's Durable Objects. That points at low-cost, isolated Linux environments at the edge as an early use case for the approach.
