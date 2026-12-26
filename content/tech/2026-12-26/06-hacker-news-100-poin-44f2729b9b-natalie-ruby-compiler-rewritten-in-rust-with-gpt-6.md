---
id: 44f2729b9b
title: Natalie Ruby compiler rewritten in Rust with GPT-6, beats CRuby+YJIT on 12-thread primes
original_title: I Built a Ruby Compiler
url: https://mpov.timmorgan.org/i-built-a-ruby-compiler-part-2/
source: Hacker News (100+ points)
kind: community
section: languages-and-tools
date: "2026-12-26"
published_at: "2026-12-25T20:05:39.000Z"
authors:
  - azhenley
comments: https://news.ycombinator.com/item?id=51053272
tags:
  - ruby
  - compilers
  - rust
  - benchmarks
  - ai-coding
  - concurrency
  - community
why_read: >-
  The original has the full benchmark table, the rewrite story, and a first-hand account of how AI
  tools changed one hacker's relationship to his craft.
rank: 6
interest_score: 6
depth_score: 7
novelty_score: 6
utility_score: 5
scored: true
model: glm-5.3
---

Natalie, an ahead-of-time Ruby compiler started in 2019 with close to 50 contributors, has been rewritten in Rust by GPT-6 through Codex, at the maintainer's direction. The model fixed numerous correctness and performance bugs in the old C++ code. The compiler now loads RubyGems, Bundler, Rack, Sinatra, ActiveSupport and Nokogiri. On a 12-core Ryzen 9 5900X, counting primes below 2 million across 12 threads takes 119ms against 357ms for CRuby with YJIT, since Natalie runs real OS threads without a global interpreter lock.

The numbers that matter for operations are start time and packaging. A compiled hello world starts in 5.9ms against 37.8ms for CRuby, and the binary ships in a container without a Ruby runtime. The trade-off is single-threaded speed. Recursive fib(30) × 24 takes 2,870ms on one thread against 212ms for CRuby with YJIT, a counterexample the author keeps in the table on purpose. The author says the runtime has room to improve single-threaded execution too.

The fib slowdown has a stated mechanism. Every compiled method invocation gets a unique return target, and all 12 threads fight to increment the same atomic counter. The author also compiled the Natalie website into an executable, then switched back to CRuby at the last minute over possible RCE vulnerabilities, so the security story is unproven. The claim that GPT-6 made the project objectively better in every way is the author's judgement, backed by these benchmarks but not an independent audit.
