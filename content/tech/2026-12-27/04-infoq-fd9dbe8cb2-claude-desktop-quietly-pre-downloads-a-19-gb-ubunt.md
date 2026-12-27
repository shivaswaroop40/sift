---
id: fd9dbe8cb2
title: Claude Desktop quietly pre-downloads a 19 GB Ubuntu VM for Cowork mode
original_title: Do You Know What Claude Installs on Your Local Machine While You’re Not Looking?
url: >-
  https://www.infoq.com/news/2026/12/claude-local-machine/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: InfoQ
kind: news
section: ai-and-ml
date: "2026-12-27"
published_at: "2026-12-27T06:06:00.000Z"
authors:
  - Olimpiu Pop
comments: null
tags:
  - claude
  - virtualization
  - macos
  - disk-footprint
  - mcp
  - local-agents
  - news
why_read: >-
  The original breaks down the directory tier by tier and explains how to extract session artefacts
  from the VM image without booting it.
rank: 4
interest_score: 7
depth_score: 7
novelty_score: 7
utility_score: 7
scored: true
model: glm-5.3
---

Giorgio Natili audited Claude Desktop's macOS support directory and found 23.6 GB of data. Roughly 19 GB is a full Ubuntu 22.04 LTS ARM64 virtual machine, pre-downloaded for Cowork mode and run under Apple's Virtualization.framework. Isolation stacks the hypervisor, a per-session bubblewrap sandbox, seccomp BPF filtering and the agent runtime. Egress allows only the Anthropic API, PyPI and npm; all other traffic, including DNS, is blocked. An in-VM MITM proxy validates OAuth tokens so credentials never reach the guest.

The finding marks a shift in what desktop AI clients are. Cowork mode manages a persistent local workstation, preloaded with Python, Node and git, rather than calling a remote sandbox, so a chat app becomes infrastructure you administer. Session storage is scoped by device ID and organisation, not user account, so signing in elsewhere does not roam the local VM state.

Most of the VM's live data is reinstallable package exhaust, not user output. One transcription session left 3.8 GB of CUDA and PyTorch libraries; a music-library task left 500 MB of JIT-compiler caches. Actual work products totalled about 318 MB across 1,655 files, roughly 3% of the 10.3 GB session disk. Natili recovered them with a pure-Python ext4 reader, producing a 661 KB Markdown context pack that can port to other MCP clients.

Reclaiming the space is partly temporary. Natili measured 20.3 GB as reclaimable, but deleting rootfs.img only worked until the next task, when the app rebuilt it from a factory seed at 9.8 GB, up from 7.4 GB, plus a 1.2 GB warm cache. Only deleting sessiondata.img reclaims space permanently, about 10 GB, and destroys unextracted session files. All numbers come from one machine.
