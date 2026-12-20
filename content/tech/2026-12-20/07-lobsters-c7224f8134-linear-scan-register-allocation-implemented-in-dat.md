---
id: c7224f8134
title: Linear scan register allocation implemented in Datalog
original_title: Linear scan register allocation in Datalog
url: https://bernsteinbear.com/blog/lsra-datalog/
source: Lobsters
kind: community
section: languages-and-tools
date: "2026-12-20"
published_at: "2026-12-19T17:59:56.000Z"
authors:
  - bernsteinbear.com via russel
  - bernsteinbear.com via russel
comments: https://lobste.rs/s/bc8opq/linear_scan_register_allocation_datalog
tags:
  - datalog
  - register-allocation
  - compilers
  - liveness-analysis
  - declarative-programming
  - community
why_read: >-
  You get the Datalog rules for liveness and the instruction encoding, plus a worked example of
  simulating an imperative algorithm declaratively.
rank: 7
interest_score: 5.7
depth_score: 7
novelty_score: 6
utility_score: 4
scored: true
model: glm-5.3
---

A new blog post describes a full linear scan register allocator written in Datalog, built by the author with Yannis Smaragdakis in a few hours at PLDI 2026. The test program is the Wimmer2010 control-flow graph, using block arguments instead of phi nodes, encoded as instruction-level facts for uses, definitions, jumps and returns. Each defining instruction gets two indices, N for its uses and N+1 for its definition, so an expiring interval is processed before a new register is needed.

The value is the boundary it draws. Problems with a fixpoint shape, such as liveness and block recovery, come out in a handful of lines, with four mutually recursive rules matching the textbook dataflow equations. Linear scan is sequential and imperative, so steps like evicting the interval that ends last must be simulated declaratively, and spilling needs a forall emulation, the most advanced pattern in the final code. Anyone weighing Datalog for program analysis gets a concrete measure of that cost.

Liveness intervals are extracted with min and max aggregation once the fixpoint has settled, not during it. Register assignment is modelled as a predicate giving the assignment after each instruction, with a special value for spilled variables. The example runs with two registers. The author admits the post is rough and that they only mostly understand the finished implementation.
