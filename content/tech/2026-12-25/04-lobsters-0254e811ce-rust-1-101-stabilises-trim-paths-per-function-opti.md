---
id: 0254e811ce
title: Rust 1.101 stabilises trim-paths, per-function optimisation and SyncView
original_title: Announcing Rust 1.101.0
url: https://blog.rust-lang.org/2026/12/24/Rust-1.101.0/
source: Lobsters
kind: community
section: languages-and-tools
date: "2026-12-25"
published_at: "2026-12-24T15:13:31.000Z"
authors:
  - blog.rust-lang.org via ettolrach
  - blog.rust-lang.org via ettolrach
comments: https://lobste.rs/s/ccll5t/announcing_rust_1_101_0
tags:
  - rust
  - cargo
  - reproducible-builds
  - optimisation
  - concurrency
  - community
why_read: >-
  The release notes detail trim-paths options and debugger caveats, SyncView examples, and the full
  list of stabilised APIs.
rank: 4
interest_score: 6.3
depth_score: 6
novelty_score: 7
utility_score: 6
scored: true
model: glm-5.3
---

Rust 1.101.0 is released. Cargo gains the trim-paths profile setting from RFC 3127, which sanitises absolute paths in build outputs, nearly a decade after the feature was first requested. The release also stabilises per-function optimisation attributes, a SyncView wrapper in std::sync, configurable default compilation profiles through build.profile and install.profile, and a switch to fetching git dependencies with the git CLI when it is installed.

trim-paths removes paths that can leak usernames or home directories and block reproducible builds. Opt in with trim-paths = "object" under profile.release. The team is considering making "object" the default for some built-in profiles, so debuggers, profilers, crash reporters and coverage tools may need checking before that lands. The git CLI change makes fetches respect local SSH configuration and authentication, and Cargo plans to require git for git fetches in a future release. net.git-fetch-with-cli=false is the temporary escape hatch.

The optimisation attributes carry caveats. #[optimize(size)], #[optimize(speed)] and #[optimize(none)] only affect optimised builds and do nothing at -C opt-level=0. They are hints to the compiler, and a speed-marked function can still come out smaller than a size-marked one. SyncView wraps non-Sync fields such as mpsc::Receiver so they are only reachable through unique access, while the rest of a struct stays sharable across threads. The compiler proves this, so there is no mutex or atomic cost.

The team is also exploring a faster dev profile that generates less debuginfo by default. Developers who rely on a debugger can set build.profile to "debug" in .cargo/config.toml to keep full support. Stabilised APIs include Vec::try_remove, slice split_once and rsplit_once, pointer cast_slice and try_cast_aligned, funnel shift operations on unsigned integers, and several NonZero conversions.
