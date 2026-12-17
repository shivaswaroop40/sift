---
id: 9cbbe5e582
title: GitHub workflow lockfiles stop tag repointing but move the risk to lock updates
original_title: "Your build pipeline is someone else’s code: What a CI lockfile fixes and what it leaves to you"
url: https://www.helpnetsecurity.com/2026/12/17/github-actions-workflow-security/
source: Help Net Security
kind: news
section: cloud-and-supply-chain
date: "2026-12-17"
published_at: "2026-12-17T07:30:53.000Z"
authors:
  - Help Net Security
comments: null
tags:
  - github-actions
  - supply-chain
  - lockfiles
  - dependabot
  - ci-security
  - news
why_read: >-
  The original sets out Dependabot's exact refusal rules for lock updates, the imposter-commit
  check, and every gap the lockfile leaves open.
rank: 8
interest_score: 7.3
depth_score: 7
novelty_score: 7
utility_score: 8
scored: true
model: glm-5.3
---

GitHub shipped workflow lockfiles in October 2026 to counter a live attack pattern. On 14 March 2025 the release tags of a widely used Action were repointed to a malicious commit that read secrets from the runner's memory and printed them into the build log; one analysis counted 218 repositories that leaked secrets. The same move hit two more actions in May 2026, with 53 tags rewritten in a little over three minutes. Datadog's 2026 report found 71% of organisations never pin actions to a commit hash.

The lockfile records the commit behind every action a workflow uses, including actions those actions call, and the runner executes the recorded commit even if the tag moves afterwards. But a lock records a decision rather than making one. Create the first lock while a tag points at a bad commit and you faithfully record the bad commit. The risk shifts from continuous and invisible to discrete events you can review, starting with the first lock and every change after it.

Dependabot, which can rewrite the lock, refuses to add workflows to it, stops and reports a dependency as unresolvable when a locked commit leaves upstream history or a release tag moves, and never writes a partial lock. An update still swaps one 40-character hash for another, so review has to target the source diff, release notes and publisher. The lock tool flags tags released in the last three days, but a change that moves a floating reference such as v4 back to an older commit is not detected.

Coverage has edges. Dependabot raises alerts for vulnerable actions referenced by semantic version, not for actions pinned to a hash, so test your scanner and keep the version beside the hash. The lock does not cover reusable workflows from other repositories, workflow inputs, secrets or container images, and it cannot see what an action downloads while it runs. Most compromises need no third-party action at all. Nx fell in August 2025 through its own workflow, and GhostAction pushed a malicious workflow into 817 repositories from stolen maintainer accounts.
