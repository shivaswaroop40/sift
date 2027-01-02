---
id: d1daaffdd1
title: Qubes OS releases first technical preview of virtio-gpu graphics stack
original_title: Qubes virtio-gpu Technical Preview
url: https://forum.qubes-os.org/t/qubes-virtio-gpu-technical-preview/44790
source: Lobsters
kind: community
section: systems
date: "2027-01-02"
published_at: "2027-01-01T15:49:15.000Z"
authors:
  - forum.qubes-os.org via nullenvk
  - forum.qubes-os.org via nullenvk
comments: https://lobste.rs/s/gmvfn9/qubes_virtio_gpu_technical_preview
tags:
  - qubes
  - virtio-gpu
  - wayland
  - xen
  - gpu
  - virtualization
  - community
why_read: >-
  You get the full install procedure, the known-issues list and the hardware requirements for trying
  Qubes' GPU-accelerated desktop preview.
rank: 4
interest_score: 5.7
depth_score: 6
novelty_score: 7
utility_score: 4
scored: true
model: glm-5.3
---

Qubes OS developer valpackett has released the first public technical preview of the project's virtio-gpu stack. The alternative graphics integration brings per-monitor fractional scaling, touchpad gestures, multi-touch and pen input, and GPU rendering to guest qubes. Trying it requires a development build, PVH dom0 running Xen 4.22 with a 7.4.0-next kernel, a Wayland session in dom0, and unstable-repo packages on both host and guest. AMD integrated GPUs are preferred.

Qubes' default graphics integration has lacked GPU acceleration and modern input handling inside its virtual machines, which limits what the security-focused desktop can usefully run. The new stack exposes a virtio_gpu DRM device to each guest and shares window buffers with the dom0 compositor over Wayland. If it matures, applications such as Firefox, Chromium and games can use real GPU hardware instead of software rendering.

The caveats are extensive. Only amdgpu and i915 drivers work, discrete GPUs are expected to be slow because of how graphics memory is allocated, and Intel GPUs have unsolved performance problems plus Vulkan flickering. Secure clipboard, drag-and-drop and pointer lock flows are unfinished, and a crash in one cross-domain Wayland context can take down the others. PVH dom0 itself may break unrelated hardware support, including laptop embedded controllers and iwlwifi in sys-net.

The stated purpose of the preview is early feedback, with the most useful reports being hardware broken by PVH dom0, since device diversity makes that hard for the developers to cover. Security, reliability and performance work is planned for 2027. Webcam forwarding is also missing, because the development kernel drops v4l2loopback.
