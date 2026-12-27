---
id: e8ed6419f0
title: Rust's LLM policy restates implied rules and leaves the split in place
original_title: Rust’s LLM policy doesn’t work
url: https://txt.ltdk.xyz/rusts-llm-policy-doesnt-work/
source: Lobsters
kind: community
section: industry
date: "2026-12-27"
published_at: "2026-12-27T08:19:01.000Z"
authors:
  - txt.ltdk.xyz via herabit
  - txt.ltdk.xyz via herabit
comments: https://lobste.rs/s/e7py4w/rust_s_llm_policy_doesn_t_work
tags:
  - rust
  - llms
  - open-source
  - governance
  - code-review
  - community
why_read: >-
  A maintainer's argument that written rules, enforcement and interpretation together form policy,
  and why Rust's LLM text changed none of it.
rank: 9
interest_score: 5.3
depth_score: 5
novelty_score: 7
utility_score: 4
scored: true
model: glm-5.3
---

A blog post argues that Rust's LLM policy does not work. The author's first point is that the policy only wrote down rules that were already implied, such as the compiler team's standing power to reject burdensome changes. It did not extend the effective scope of Rust's rules. The second point is that the community split behind the policy persists. Most project members do not sit on the review rotation, and most dislike LLMs.

The mechanism generalises to any project. The author models policy as a mathematical theory. Written rules are the axioms, and decisions about enforcement and interpretation add the consequences. The effective policy is the union of all three, so restating an implied rule in explicit text changes nothing. The post also argues that large companies favour Rust for LLM tooling because safe Rust makes code that looks correct more likely to be correct.

The policy is framed as a product of a power vacuum. Reviewers received piles of LLM-generated contributions and did not know what they were allowed to do about them. The author has an alternative policy RFC, which has stalled, and attributes the faults to committee process rather than any individual. This is an opinion essay. The claims about reviewer participation and project sentiment carry no data.
