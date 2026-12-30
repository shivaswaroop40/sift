---
id: 926b5ab246
title: Parcel 3 alpha rewrites the bundler in Rust and claims 100x faster cold builds
original_title: "Parcel 3 Alpha: Full Rust Rewrite, Native Plugins, and 100x Cold Build Speedup"
url: >-
  https://www.infoq.com/news/2026/12/parcel-3-alpha-rust/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: InfoQ
kind: news
section: languages-and-tools
date: "2026-12-30"
published_at: "2026-12-30T07:52:00.000Z"
authors:
  - Daniel Curtis
comments: null
tags:
  - parcel
  - rust
  - bundler
  - javascript
  - build-tools
  - news
why_read: >-
  The original has the full benchmark tables, the migration steps for running Parcel 3 alongside v2,
  and the maintainers' reasoning on scope hoisting.
rank: 9
interest_score: 6
depth_score: 6
novelty_score: 7
utility_score: 5
scored: true
model: glm-5.3
---

The Parcel team shipped the first alpha of Parcel 3 on 4 November 2026, a ground-up rewrite of the bundler in Rust. It runs the CLI, dev server, transformers, bundler and optimisers inside a single native binary with no Node.js dependency, and cuts the install footprint from roughly 120 MB to under 30 MB with zero npm dependencies. An alpha 3 followed on 18 November, adding built-in static site features.

The project's own figures, using React Spectrum as the reference workload, claim up to 100x faster cold builds. A 340-page documentation site builds in 810 ms against 87.59 s on Parcel 2. A Storybook of around 100 entries drops from 16.62 s to 572 ms. Peak memory on the docs build falls from 13.9 GB to 2.1 GB.

The rewrite trades some features for speed. Scope hoisting is gone from JavaScript output, which the maintainers argue reduces bug surface and enables top-level await. TypeScript declaration generation, compressor plugins, custom bundler plugins and a programmatic JS API are not yet back. Babel and PostCSS no longer run automatically when their config files are found. JavaScript plugins now run on an embedded QuickJS runtime, with a stable C ABI and SDKs for Rust, Go and Swift for native plugins.

Independent numbers are narrower. In the community-maintained build-tools-performance benchmark dated 23 December 2026, Parcel 3.0.0-alpha.5 took the lowest uncached production build time and lowest peak dev memory on the react-5k workload. Its HMR at 193 ms trails Rspack at 71 ms and Rsbuild at 66 ms, and it does not hold the lowest steady dev memory. The benchmark notes that variable GitHub Actions hardware can produce inconsistent results.
