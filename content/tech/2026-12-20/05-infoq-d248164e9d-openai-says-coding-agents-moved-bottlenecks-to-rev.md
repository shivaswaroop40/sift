---
id: d248164e9d
title: OpenAI says coding agents moved bottlenecks to review, merges and testing
original_title: "OpenAI at QCon AI NY 2026: How AI Reshapes Organizations"
url: >-
  https://www.infoq.com/news/2026/12/openai-software-factory/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: InfoQ
kind: news
section: ai-and-ml
date: "2026-12-20"
published_at: "2026-12-19T14:17:00.000Z"
authors:
  - Andrew Hoblitzell
comments: null
tags:
  - openai
  - coding-agents
  - software-delivery
  - code-review
  - ci-cd
  - git
  - news
why_read: >-
  Get the concrete details on OpenAI’s review queues, rebuilt git server, selective testing and
  automated rollouts, plus its remaining human controls.
rank: 5
interest_score: 6.3
depth_score: 6
novelty_score: 7
utility_score: 6
scored: true
model: kimi-k3
---

At QCon AI New York 2026, OpenAI’s Jason Zhou described a “software factory” where engineers hand off maintenance and improvement of a codebase. He said OpenAI took about six years to reach its first million pull requests and six months to reach its second. Faster code generation, he argued, has not accelerated customer value at the same rate. Product decisions, review, integration, testing and release now absorb the pressure.

For platform teams, the operational details are more useful than Zhou’s deliberately exaggerated claims that IDEs, pull requests and git servers are “dead”. Most OpenAI changes probably bypass traditional IDEs, with scope and acceptance criteria agreed in Slack or Linear. Teams decide which changes need human review, while an internal Flow tool queues them and review agents initially run in shadow mode. Agent traffic also pushed merge success below 90%, prompting a ten-week rebuild of source control.

The rebuilt system coordinates pushes per branch rather than per repository and caches Git pack files, because one change can trigger 30 CI jobs. OpenAI runs a selected minimum of tests before merging and the full suite afterwards, explicitly accepting more breakage on main. A “notarized pull” provides a trusted starting point, and an agent may clear a merge despite red CI if the failure is unrelated and did not prevent validation.

Deployment follows the same pattern. A performance agent investigates regressions, an adversarial agent challenges it, and rollout expands against criteria engineers set beforehand. Zhou said people stay in the loop where rules such as SOX require it, because humans take responsibility. He also expects incidents to rise with change volume and called context engineering a major unsolved problem. His closing argument was that organisations should now shorten the path from release to realised customer value.
