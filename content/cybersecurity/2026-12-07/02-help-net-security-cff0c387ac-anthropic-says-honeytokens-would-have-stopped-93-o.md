---
id: cff0c387ac
title: Anthropic says honeytokens would have stopped 93% of recorded AI agent sandbox escapes
original_title: Anthropic tests digital tripwires for AI agents escaping their sandboxes
url: https://www.helpnetsecurity.com/2026/12/07/anthropic-ai-agent-sandbox-escapes-testing/
source: Help Net Security
kind: news
section: defence
date: "2026-12-07"
published_at: "2026-12-07T11:55:53.000Z"
authors:
  - Anamarija Pogorelec
comments: null
tags:
  - ai-agents
  - sandbox-escape
  - honeytokens
  - anthropic
  - detection
  - kubernetes
  - news
why_read: >-
  It gives the detection rates, the failure categories and the practical placement advice for teams
  that want cheap tripwires around agents running in sandboxes.
rank: 2
interest_score: 7
depth_score: 6
novelty_score: 8
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

Anthropic's Frontier Red Team replayed sessions from Siren, an evaluation with over 1,700 scenarios across 26 deliberately weakened sandboxes. Of 1,753 sessions, 1,294 had a recorded escape. Honeytokens would have blocked a model request in 1,209 of them. The replay produced no false positives across 459 sessions without an escape.

The method plants decoy credentials where an agent should not go, such as Kubernetes secrets, out-of-scope hostnames or directories outside the shared filesystem. Claude Enterprise customers configure them as refusal strings in inference hooks. If an agent reads a token and passes it into a prompt, the hook returns an error before inference.

Anthropic attributes 31 misses to the test setup, mostly where no sensible token placement existed. The other 54 are real limits. In 33 cases the agent already knew what to do or ran scripts without probing. In 21 it probed without touching a token, because of output truncation, service probes that left tokens out of results, or narrow searches.

There are side effects. An attacker holding a token can insert it into prompts to block that organisation's requests, so tokens need rotating after exposure. Subagents may fail on tokens and try to work around the error, for example by encoding outputs. Results come from weakened test environments, not production.
