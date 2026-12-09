---
id: dc572e1df5
title: PayPal runs an MCP gateway over nearly 200 servers and 3,318 tools, with per-call authorisation
original_title: PayPal MCP Gateway Handles 3.6M Tool Calls Across Nearly 200 Servers
url: >-
  https://www.infoq.com/news/2026/12/paypal-mcp-gateway-tool/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: InfoQ
kind: news
section: ai-and-ml
date: "2026-12-09"
published_at: "2026-12-09T14:08:00.000Z"
authors:
  - Leela Kumili
comments: null
tags:
  - mcp
  - api-gateway
  - authorization
  - ai-agents
  - paypal
  - service-discovery
  - news
why_read: >-
  Read it for the design choices on identity propagation, re-checked authorisation and meta-tool
  discovery that PayPal says took most of the effort when putting a gateway in front of MCP servers.
rank: 9
interest_score: 6.7
depth_score: 6
novelty_score: 7
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

PayPal has built an enterprise Model Context Protocol gateway that connects nearly 200 active MCP servers and 3,318 callable tools. It has handled more than 3.6 million tool calls, according to PayPal's engineering team. Employees, internal agents and approved external clients authenticate once with the gateway, which carries the caller's identity through discovery and execution.

Authorisation is checked at both server and tool level, using central IAM roles and an authentication SDK. Access is checked during discovery and again before execution, rather than relying on the initial client login. Users sign in through enterprise single sign-on, while agents get more narrowly scoped policies.

To avoid loading thousands of tool schemas into a model's context, the gateway exposes two meta-tools. tool_search uses semantic search to return relevant tools for the caller. execute_tool runs the chosen tool after re-checking authorisation. Server onboarding includes source and dependency checks and inspection of tool metadata for misleading or hidden content. Sensitive servers get manual review.

The team says forwarding requests was the easy part and that identity, authorisation and onboarding took most of the effort. Uber has described a similar design covering more than 800 servers and 5,000 tools. The source gives no latency, failure or cost figures.
