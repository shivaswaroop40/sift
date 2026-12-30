---
id: 0d4358ce5c
title: GitHub uptime fell below 90% over the past year as agent-generated code surged
original_title: GitHub alternatives for the "AI era"
url: https://blog.pragmaticengineer.com/github-alternatives-for-the-ai-era/
source: The Pragmatic Engineer
kind: blog
section: industry
date: "2026-12-30"
published_at: "2026-12-29T14:32:47.000Z"
authors:
  - Gergely Orosz
comments: null
tags:
  - github
  - uptime
  - source-control
  - ai-agents
  - forges
  - blog
why_read: >-
  A comparison of every serious GitHub alternative, with throughput claims, hosting regions and the
  enterprise features each one lacks.
rank: 7
interest_score: 6.3
depth_score: 6
novelty_score: 6
utility_score: 7
scored: true
model: glm-5.3
---

The Pragmatic Engineer reports GitHub's availability dipped below a single nine over the past year, meaning outages roughly 10% of the time, about three days each month. Availability still sits below 95% today, per the third-party tracker The Missing GitHub Status Page. The claimed cause is a 10x or greater rise in agent-generated code, which GitHub was unprepared for. GitHub has also been without a CEO since Thomas Dohmke left in mid-2025.

For teams running CI, reviews and deployments through GitHub, that outage rate blocks work directly. The survey finds few alternatives that are both performant and proven with large repos. Entire, founded by Dohmke, claims more than 400 pushes per second, around 10x faster than any rival, with GitHub-compatible mirroring and private repo hosting in six regions. It reworks the pull request as Trails, a flow built for agents pushing new changes after feedback.

Anthropic and OpenAI both outgrew GitHub and built their own systems. Anthropic's Scion runs on Meta's open source Sapling and the Mononoke server. OpenAI's Pando is an in-house git backend with published architecture notes. Neither is open source, so other companies cannot adopt them directly. Cursor Origin, renamed Grok Build, is in early beta without audit logs or SSO, and the author flags that Grok CLI uploaded local files to the cloud without telling users.

The remaining options each carry a catch. Cloudflare Artifacts is a storage primitive with no UI and no published pricing or limits. Codeberg, a nonprofit running Forgejo, disallows projects that are mostly AI-generated code. OpenAI acquired Pierre, whose Code Storage was gaining traction, with the deal pending regulatory approval. GitLab is working on its Duo agent platform. The author discloses he invests in Entire and was an investor in Graphite, the team behind Cursor Origin.
