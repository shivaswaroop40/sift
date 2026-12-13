---
id: d0fc6d7d97
title: Continuation-passing style avoids boxing multiple return values at constant cost
original_title: Multiple Return Values, Without Boxing
url: https://jnkr.tech/blog/unboxed-multiple-returns
source: Lobsters
kind: community
section: languages-and-tools
date: "2026-12-13"
published_at: "2026-12-13T13:51:44.000Z"
authors:
  - jnkr.tech by josephjnk
  - jnkr.tech by josephjnk
comments: https://lobste.rs/s/gt11rp/multiple_return_values_without_boxing
tags:
  - typescript
  - performance
  - closures
  - garbage-collection
  - continuation-passing-style
  - community
why_read: >-
  A worked TypeScript example of using closures and continuation-passing style to remove
  per-iteration allocations, plus the conditions where the trick applies.
rank: 7
interest_score: 6
depth_score: 7
novelty_score: 6
utility_score: 5
scored: true
model: glm-5.3
---

Joseph Junker shows how to return multiple values from a callback without allocating a wrapper object on each call. In a standard unfold, the step function returns an object holding the next seed and the result, which unfold immediately pulls apart and discards. His version instead passes the callback two closures, step and end, which mutate unfold's local state directly. The callback becomes a higher-order function in continuation-passing style.

The discarded objects must be collected by the garbage collector, which the author says his benchmarks show as a performance hit on large arrays. The trade-off is the point. Boxing is not gone entirely. The two closures are still allocated, but once per unfold call rather than once per step, so a constant cost buys a linear reduction in allocation. The technique needs a callback that runs repeatedly, whose return value steers the higher-order function, and an implementation with mutable state.

Type safety rests on a generic return type. The callback must return a T it cannot fabricate, so the type system forces it to call step or end to obtain one. Nothing stops a caller invoking step twice, so the guarantee is partial, and Junker suggests linear types would close the gap. He calls the technique highly situational, shows it only in TypeScript, and believes it transfers. The excerpt ends before the benchmark figures, so the size of the win is unstated.
