---
id: bb23b71c9d
title: OpenTelemetry context survives broker publishes but is lost on consume in five of nine setups
original_title: When OpenTelemetry context survives a message broker, and when it doesn’t
url: >-
  https://www.cncf.io/blog/2026/12/25/when-opentelemetry-context-survives-a-message-broker-and-when-it-doesnt/
source: CNCF
kind: blog
section: systems
date: "2026-12-26"
published_at: "2026-12-25T12:00:00.000Z"
authors:
  - Joe Horsnell
  - Signadot
comments: null
tags:
  - opentelemetry
  - tracing
  - kafka
  - rabbitmq
  - context-propagation
  - blog
why_read: >-
  The original has the full per-language results table, the harness design and the raw headers
  behind every outcome.
rank: 3
interest_score: 6.7
depth_score: 7
novelty_score: 6
utility_score: 7
scored: true
model: glm-5.3
---

Signadot built an open source test harness and ran it against nine OpenTelemetry setups across eight languages, with Kafka 3.9.1 and RabbitMQ 3.13 in containers. Each relay receives a message and sends a new one from inside its handler without touching headers, so whatever appears downstream was carried by the instrumentation. Publishing works in eight of nine setups. Consuming fails in five, losing the trace, the baggage or both on at least one broker.

The most misleading failure is a new trace ID. The traceparent header arrives, so the tracing UI looks healthy, but the trace is severed and the baggage that identified the tenant is gone. Only Java and Node.js passed everything with no code changes. Go and Rust passed only where the application wired the propagator by hand.

Two causes explain most of it. OpenTelemetry's messaging conventions recommend span links rather than parent-child relationships by default, and a link alone neither makes the producer's context current nor carries baggage. The client library's API shape matters too. With a callback, the instrumentation can activate context before your handler runs. With a fetch-style consumer, the call has already returned.

Read the table with care. Each relay calls out directly from its handler, so handing work to a thread pool or a background job can lose context even where a setup shows a pass. PHP injects nothing on publish. Ruby's gRPC server is uninstrumented, so gRPC requests start a new trace. Raw headers from the 14 December 2026 run are published.
