---
id: c7fd34473f
title: Linux 7.4 replaces Android's C Binder driver with Rust
original_title: Rustifarians or cRustacean? Rust grows ever more important in Linux
url: >-
  https://www.theregister.com/columnists/2026/12/12/rustifarians-or-crustacean-rust-grows-ever-more-important-in-linux/5316030
source: The Register
kind: news
section: systems
date: "2026-12-13"
published_at: "2026-12-12T08:33:00.000Z"
authors:
  - Steven J. Vaughan-Nichols
comments: null
tags:
  - linux
  - rust
  - android
  - kernel
  - security
  - news
why_read: >-
  The original gives the maintainer quotes, the CVE history behind the switch, and the adoption
  numbers showing where Rust in the kernel goes next.
rank: 9
interest_score: 6
depth_score: 6
novelty_score: 7
utility_score: 5
scored: true
model: glm-5.3
---

Linux 7.4 will ship with Android's Binder driver written only in Rust. The C version is gone rather than optional. Binder is Android's inter-process communication driver and handles every screen touch, permission check and cross-app message. Stable maintainer Greg Kroah-Hartman called the Rust version stable and said it will run in a few billion devices.

The switch matters because Binder is the first major kernel subsystem to be replaced wholesale by Rust. Google's internal Red Team found Binder had more CVEs than any other Android subsystem. Google engineer Carlos Llamas said 15 years of C growth had made the driver painful to maintain and prone to vulnerabilities when landing new features.

Rust for Linux activity is growing. Patch volume rose from 2,500 to 4,000 in a year, with 200 new submitters. Rust entries in the kernel's MAINTAINERS file grew from 20 to 32, and the core team from seven to 11. Maintainer Miguel Ojeda says 99.8 percent of kernel maintainers have been open to Rust, and that performance is on par.

Rust remains a small share of the kernel, at 64,110 lines in 7.4-rc2, or 0.22 percent, rising to 0.46 percent with vendored crates. That is 84 times the level in Linux 6.1. Likely next candidates are the Nova Nvidia GPU driver and the graphics DRM stack, where maintainer Dave Airlie plans to require Rust for new drivers.
