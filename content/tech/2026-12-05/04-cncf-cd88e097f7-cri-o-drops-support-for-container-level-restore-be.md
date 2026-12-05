---
id: cd88e097f7
title: CRI-O drops support for container-level restore because it cannot enforce trusted checkpoints
original_title: CRI-O ended support for container-level restore
url: https://www.cncf.io/blog/2026/12/04/cri-o-ended-support-for-container-level-restore/
source: CNCF
kind: blog
section: security
date: "2026-12-05"
published_at: "2026-12-04T12:30:00.000Z"
authors:
  - Ayato Tokubi (CRI-O Maintainer)
comments: null
tags:
  - cri-o
  - kubernetes
  - criu
  - checkpoint-restore
  - container-security
  - cncf
  - blog
why_read: >-
  The original has the config values, the fixed versions and the exact scope of what counts as a
  vulnerability, which you need to audit nodes that use checkpointing.
rank: 4
interest_score: 7.3
depth_score: 6
novelty_score: 8
utility_score: 8
scored: true
model: claude-sonnet-5-5
---

CRI-O maintainers have declared container-level restore unsupported on all supported versions. Restore rebuilds a container from saved process state using CRIU. The existing path cannot ensure that only trusted checkpoints reach CRIU, nor apply the destination's security policy. Checkpoint creation, including for forensics, stays supported.

A checkpoint holds process memory, registers, credentials, Linux capabilities and seccomp state. Restoring it can reinstate those attributes instead of the security context requested in the Pod spec. A workload that looks restricted in Kubernetes configuration could therefore run with privileges that configuration never granted. Checkpoints arrive through the normal image path, which says nothing about who made them.

The maintainers say this is not a CRIU vulnerability. CRIU documents that it assumes authentic, untampered input and leaves that guarantee to the integrating runtime. Issues confined to the unsupported restore feature will no longer be treated as CRI-O vulnerabilities. Bypassing restore disablement remains in scope.

The container_level_enabled setting defaults to checkpoint_only, introduced in CRI-O 1.35.9, 1.36.6 and 1.37.0. The value checkpoint_restore still enables restore, but operators then own trusted input and privilege checks. Configuration overrides may apply, so check each node. Pod-level checkpoint and restore with explicit authorisation is planned but not supported.
