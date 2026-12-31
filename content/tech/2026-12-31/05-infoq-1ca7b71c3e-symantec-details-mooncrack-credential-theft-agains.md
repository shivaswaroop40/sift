---
id: 1ca7b71c3e
title: Symantec details Mooncrack credential theft against LiteLLM gateways and MCP servers
original_title: >-
  Symantec Uncovers Mooncrack, a Credential-Stealing Campaign Against LiteLLM Gateways and MCP
  Servers
url: >-
  https://www.infoq.com/news/2026/12/mooncrack-credential-stealing/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: InfoQ
kind: news
section: security
date: "2026-12-31"
published_at: "2026-12-31T07:07:00.000Z"
authors:
  - Olimpiu Pop
comments: null
tags:
  - litellm
  - mcp
  - credential-theft
  - ssrf
  - ai-gateways
  - honeypot
  - news
why_read: >-
  The Symantec report gives the full request timeline, payload details and endpoint-by-endpoint
  mitigation guidance for LiteLLM and MCP deployments.
rank: 5
interest_score: 6.7
depth_score: 6
novelty_score: 7
utility_score: 7
scored: true
model: glm-5.3
---

Symantec has disclosed Mooncrack, a credential-stealing campaign against LiteLLM proxies and MCP tool-calling interfaces, observed on an internet-facing AI honeypot. All traffic came from a single US IP address hosted on HostPapa. Between 10 and 16 October 2026 the attacker sent 267 requests covering reconnaissance, token spraying and three credential-theft techniques. A second phase began on 17 October with an MCP JSON-RPC handshake declaring protocol version 2025-06-18 and client mooncrack version 1, followed by 399 requests to /.git/config at a median interval of 44 minutes.

The attacker used SSRF through LiteLLM's /health/test_connection endpoint, pointing the api_base parameter at an external listener and then at the AWS instance metadata endpoint to pull temporary IAM role credentials. MCP payloads duplicated a Python exfiltration script across the code, python_code, tool_input and input JSON keys to dump environment variables and POST them to port 9999. Three /v1/chat/completions requests carried UNION SELECT SQL injections in the Bearer token against LiteLLM's credentials, proxy model and config tables.

AI gateways aggregate API keys from multiple providers and often inherit cloud IAM roles, so a single proxy compromise can mean full cloud account takeover or LLMjacking. Symantec advises removing admin and test endpoints such as /health/test_connection, /key and the actuator paths from the public internet, enforcing authentication on every tool endpoint, running tool callers in least-privilege sandboxes, keeping secrets in a dedicated manager rather than raw environment variables, replacing the default master key, and enforcing IMDSv2 with a hop limit of one on AWS.

The evidence is narrow. Everything in the report comes from one honeypot, and no payload executed, no credential left the environment and no outbound connection was made. Attribution rests on a single source IP and the mooncrack client ID, with no link to a named threat actor and no success rate against live deployments. Symantec also notes that the mitigations add configuration complexity and latency that teams must weigh against fast multi-model onboarding.
