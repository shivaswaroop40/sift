---
id: 02e7a0dc25
title: Rust Temporal library behind Chrome and Node reaches 1.0, renamed to temporal
original_title: "Temporal v1.0: temporal_rs is now temporal | Boa JS"
url: https://boajs.dev/blog/2026/12/21/temporal-release-1-0
source: Lobsters
kind: community
section: languages-and-tools
date: "2026-12-21"
published_at: "2026-12-21T12:20:06.000Z"
authors:
  - boajs.dev via JaseW
  - boajs.dev via JaseW
comments: https://lobste.rs/s/cjqfr9/temporal_v1_0_temporal_rs_is_now_temporal
tags:
  - rust
  - temporal
  - ecmascript
  - time-zones
  - javascript-engines
  - community
why_read: >-
  The full post lists every API change, the UTF-16 and parser interfaces, and the cargo command that
  pins time zone data to ICU4X 2.4.
rank: 8
interest_score: 6
depth_score: 5
novelty_score: 7
utility_score: 6
scored: true
model: glm-5.3
---

The Boa project's Rust implementation of ECMAScript's Temporal API has reached version 1.0 and dropped the temporal_rs name for temporal. The Temporal proposal is complete and due to be part of ECMAScript 2027, and the team says breaking changes will now only come with a new major version. Upgrading means swapping the Cargo.toml dependency and renaming imports. A deprecated temporal_rs 1.0 re-exports everything for those not ready to rename.

This is the implementation that powers Temporal in Chrome, Node.js, Boa and Kiesel, so its spec alignment reaches well beyond Rust. New in 1.0 are UTF-16 parsing via from_utf16 on the main types, a TemporalParser that separates parsing from value creation so engines can run user code between the steps, and an optional ICU4X time zone provider that lets engines refresh zone data without a library release.

The performance change is a real trade-off. Reading fields such as hour or year from a ZonedDateTime is faster because the local date and time is now computed once at creation. Creating values is slower in exchange. Parsing, adding a duration and changing time zone all pay the cost up front, and string formatting is slower in this release. Code that reads several fields per value should be faster overall. Code that mostly creates values and reads few fields may be slower.

The minimum supported Rust version is now 1.95, up from 1.86. Zone data moves from IANA 2025c to 2026e, matching ICU4X 2.4, and daylight saving bugs are fixed for zones such as Africa/Cairo and America/Santiago. Some inputs now give different results. Changing a ZonedDateTime field now defaults to prefer for the offset, so setting the month to June on 2024-03-01T12:00:00-05:00[America/New_York] gives 2024-06-01T12:00:00-04:00[America/New_York] instead of an error. With compiled_data, Cargo may pick newer jiff-tzdb data; pin 0.1.9 to match ICU4X exactly.
