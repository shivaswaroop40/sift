---
id: 9843386fb3
title: OpenAI keynote argues agents need grants scoped to a single request
original_title: >-
  QCon AI NY 2026 - When Software Becomes a User: Identity and Authorization for Agents in
  Production
url: >-
  https://www.infoq.com/news/2026/12/agent-identity-authorization/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: InfoQ
kind: news
section: ai-and-ml
date: "2026-12-19"
published_at: "2026-12-18T16:18:00.000Z"
authors:
  - Andrew Hoblitzell
comments: null
tags:
  - agents
  - authorization
  - identity
  - security
  - openai
  - news
why_read: >-
  The original spells out the grant and revocation semantics, the verified loop pattern and how
  OpenAI runs the design in Daybreak Red Team.
rank: 10
interest_score: 6.3
depth_score: 5
novelty_score: 7
utility_score: 7
scored: true
model: glm-5.3
---

Nancy Wang, who leads cyber products at OpenAI, opened QCon AI New York 2026 with a keynote on identity and authorization for agents. Her premise is that identity systems assume a human behind every credential, while agents act for many users, spawn subagents and run unsupervised for hours. Authentication is not the hard part. Authorization is. Her design starts from the request, not the agent. A coordinator asks each affected service through that service's own worker, and each service decides whether to allow the check and keeps its own credentials.

For teams pointing agents at production, both obvious access models fail. A service account that reads deployment records for every service gets reused for unrelated tasks, and a leaked long-lived key exposes every service that accepts it. Giving the agent the engineer's own access fails more quietly. The agent truthfully reported that every deployment it checked was patched, having seen only payroll, while billing ran two versions and orders stayed on the old one.

A grant is narrow and short-lived. Payroll issues a worker a grant to read one deployment record for one investigation until five o'clock, and a worker that delegates can only pass on less. Revocation is the harder case. If the engineer cancels at 4:58, a service that checks the parent grant denies a 4:59 read, while one that only validates a signed token locally still allows it. Wang also keeps credentials out of the model's context window, where a secret can spread into tool results and saved traces.

Before an agent changes anything, Wang's verified loop requires the owner to define done up front. In a demo, an agent drafting release notes for 1,247 commits got nothing when the API returned only 1,000. With complete inputs it earned a ten-minute grant to open a draft pull request. Production checks compare commit IDs rather than counts. OpenAI built the architecture for Daybreak Red Team, its penetration-testing product, where each worker runs in a gVisor sandbox and reaches targets through a relay the customer controls.
