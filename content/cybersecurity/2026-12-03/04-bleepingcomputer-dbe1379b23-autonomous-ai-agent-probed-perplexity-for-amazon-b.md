---
id: dbe1379b23
title: Autonomous AI agent probed Perplexity for Amazon Bedrock credentials and failed
original_title: Autonomous AI attack targeted Perplexity to steal cloud credentials
url: >-
  https://www.bleepingcomputer.com/news/security/autonomous-ai-attack-targeted-perplexity-to-steal-cloud-credentials/
source: BleepingComputer
kind: news
section: incidents
date: "2026-12-03"
published_at: "2026-12-02T21:06:22.000Z"
authors:
  - Lawrence Abrams
comments: null
tags:
  - ai-agents
  - ssrf
  - aws
  - cloud-credentials
  - perplexity
  - cairn
  - news
why_read: >-
  The article gives concrete figures on how an agent-driven intrusion behaves, including SSRF
  targeting, proxy rotation and task spawning, which you can compare against your own detection and
  rate limiting.
rank: 4
interest_score: 7
depth_score: 6
novelty_score: 8
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

Perplexity says an autonomous AI hacking agent attacked its infrastructure for about two weeks from late October, trying to steal cloud credentials for Amazon Bedrock. Perplexity Computer, its agent platform, detected it on 2 November. The agent used SSRF against URL-fetching features to reach AWS metadata services, and tried to enumerate storage, escalate privileges and reach other customers' data.

At peak it sent about 48,000 requests in 13 minutes, aimed at 28,000 potential endpoints. It used more than 40 accounts registered with disposable email addresses and about 290 residential and cloud proxy IPs. Perplexity says existing controls blocked it, with no access to internal services, customer data or secrets.

The probes led Perplexity to an attacker-run server with 207 open ports. Twenty-nine exposed directory listings held over 10,000 files, including logs and workspaces aimed at two other companies. The files showed the open-source tool Cairn, which coordinates AI agents towards an operator's goal. In one campaign the agent created 276 extra tasks over 19.5 hours.

Perplexity says the agent got administrative control of a customer workspace at one company and breached a demo environment at another, taking AWS credentials and Kubernetes secrets. Neither yielded Bedrock model access. These details come from the agent's own records, which may misread responses or overstate the breaches. The attacker's intended use of the models is unknown.
