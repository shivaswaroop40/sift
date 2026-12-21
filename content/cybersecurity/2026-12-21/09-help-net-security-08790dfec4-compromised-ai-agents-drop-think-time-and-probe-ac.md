---
id: 08790dfec4
title: Compromised AI agents drop think-time and probe across systems at once
original_title: Your compromised AI agent may look like a productive one
url: https://www.helpnetsecurity.com/2026/12/21/ankita-gupta-akto-ai-agent-monitoring/
source: Help Net Security
kind: news
section: defence
date: "2026-12-21"
published_at: "2026-12-21T07:00:30.000Z"
authors:
  - Mirko Zorz
comments: null
tags:
  - ai-agents
  - threat-detection
  - behavioral-monitoring
  - incident-response
  - identity
  - news
why_read: >-
  Gupta explains which behavioural tells vanish when an agent drives an attack, what agent logs
  should record, and how to trace a compromised run back to its identity.
rank: 9
interest_score: 6
depth_score: 5
novelty_score: 7
utility_score: 6
scored: true
model: glm-5.3
---

Ankita Gupta, CEO of Akto, describes how attacks run by AI agents differ from human intrusions. The first tell to disappear is think-time, so reconnaissance, hypothesis and exploit attempts arrive back-to-back with almost no gap. Agents also work broadly, cheaply trying dozens of variations across auth, MCPs, APIs, tools and data at once. In one red-team engagement, an agent planted a crafted message in a support ticket, which was pulled into a knowledge base and later referenced to change the support agent's behaviour.

This matters because agents act through legitimate tools, valid credentials and approved APIs, so authorisation checks catch only half the problem. An agent can take a wrong action while nothing about its access was technically unauthorised. Without an execution trace covering tools invoked, MCP servers reached and records changed, a productive agent and a compromised one look identical until the damage surfaces elsewhere. Shared credentials make this worse, leaving investigators guessing whether a person or an agent acted.

The numbers are concrete. One employee's machine held about 400 agent skills, roughly half of them malicious. Gupta would stop trusting company-wide mean time to detect as a standalone board metric, and instead place first detection, first confirmed harmful action, and containment on one timeline. Every agent needs its own identity, separate from employee logins and scoped to the task, so actions trace back to the agent that took them.

For investigation, start with the audit log of the system that owns the record, confirm what changed, then match that event to the agent run and the identity that made the call. Every action should trace to the agent, the human or system that delegated authority, and the policy it ran under. Few companies capture agent activity in enough detail to answer those questions today.
