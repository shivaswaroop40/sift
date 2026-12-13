---
id: 015d9a0324
title: Atlassian tutorial traces AI agent workflow retries with per-attempt OpenTelemetry spans
original_title: How to trace multi-stage AI agent workflows with OpenTelemetry
url: >-
  https://www.cncf.io/blog/2026/12/11/how-to-trace-multi-stage-ai-agent-workflows-with-opentelemetry/
source: CNCF
kind: blog
section: infrastructure
date: "2026-12-13"
published_at: "2026-12-11T12:00:00.000Z"
authors:
  - Prasanna Bableshwar
  - Atlassian
comments: null
tags:
  - opentelemetry
  - tracing
  - ai-agents
  - jaeger
  - instrumentation
  - blog
why_read: >-
  Working code and span schemas for tracing agent retries, plus the propagation and deployment
  caveats you will hit when adapting the demo to real tools.
rank: 6
interest_score: 6.7
depth_score: 7
novelty_score: 6
utility_score: 7
scored: true
model: glm-5.3
---

Atlassian has published a CNCF tutorial on tracing a plan-execute-review agent workflow with OpenTelemetry, the Collector, and Jaeger. The demo replaces model calls, repository operations, and test runs with timed waits and canned results, so retry and failure paths repeat without external services. Each stage attempt becomes its own span carrying an agentic.stage.attempt attribute, and a bounce event on the root records review as the source and execute as the target.

The point is visibility into hidden rework. A run that reports complete can include a full second implementation and test cycle. Because the runner creates new spans for each attempt rather than reopening the first, you can compare attempt durations and their tool calls independently. The post also separates expected branches from real failures. A review bounce is a verdict, capped at three before an escalated outcome. A failed tool call marks the tool, stage, and workflow as errors.

Two caveats for anyone copying the setup. The Jaeger container uses in-memory storage and publishes ports without authentication or encrypted transport, so traces vanish when the container is recreated and the stack belongs on a trusted development machine. The span context detail matters if you adapt the code. The context passed to startSpan sets the parent-child link but does not become the active context, so automatic HTTP or database instrumentation needs a context manager, and cross-service calls need inject and extract.
