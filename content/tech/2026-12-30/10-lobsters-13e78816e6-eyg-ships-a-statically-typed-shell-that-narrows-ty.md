---
id: 13e78816e6
title: EYG ships a statically typed shell that narrows types across executions
original_title: Building a statically typed shell
url: https://crowdhailer.me/2026-12-29/statically-typed-shell/
source: Lobsters
kind: community
section: languages-and-tools
date: "2026-12-30"
published_at: "2026-12-29T13:14:05.000Z"
authors:
  - crowdhailer.me by crowdhailer
  - crowdhailer.me by crowdhailer
comments: https://lobste.rs/s/dcizs5/building_statically_typed_shell
tags:
  - shell
  - static-typing
  - type-system
  - eyg
  - structural-editing
  - community
why_read: >-
  You get the design rationale for typing an interactive shell, including how narrowing works across
  executions and where the author chose to skip annotations.
rank: 10
interest_score: 5.7
depth_score: 6
novelty_score: 6
utility_score: 5
scored: true
model: glm-5.3
---

The author of EYG has built a statically typed, structurally edited shell. The motivation is that applications written in typed languages such as Gleam are built, deployed and managed with untyped shell commands, which are rarely tested and often destructive. The shell type-checks on every key press, narrows the types of values in scope, generates match branches from a type, and shows the type of the focused expression plus a view of effects performed.

The hard problem is that a shell is not a package. Each execution can reuse values from a previous one, so type checking must account for the values of earlier expressions. EYG's structural type system and extensible tagged unions allow narrowing. !int_parse returns Ok(Integer) | Error({}); once the expression has run, the type narrows to the variant that actually occurred, and the editor generates only that branch.

Two design choices keep ceremony low. Type annotations are never mandatory, and structural typing means a function reading a name field works with any record that has one, without defining a User type. Checking is also optional. The checker reports unhandled error cases, such as a web response that may not be valid UTF-8, but the code can still run. Install EYG and start the shell with eyg tui.
