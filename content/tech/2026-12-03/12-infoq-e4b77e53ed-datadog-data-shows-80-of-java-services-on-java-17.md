---
id: e4b77e53ed
title: Datadog data shows 80% of Java services on Java 17 or later, with p99 latency falling
original_title: Datadog State of Java Report
url: >-
  https://www.infoq.com/news/2026/12/datadog-java-report-2026/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: InfoQ
kind: news
section: languages-and-tools
date: "2026-12-03"
published_at: "2026-12-02T16:00:00.000Z"
authors:
  - Ben Evans
comments: null
tags:
  - java
  - datadog
  - jvm
  - garbage-collection
  - observability
  - latency
  - news
why_read: >-
  You get a usage-based benchmark for Java version, JDK vendor and framework choices, with latency
  by version, though the sample is limited to Datadog customers.
rank: 12
interest_score: 6.3
depth_score: 6
novelty_score: 6
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

Datadog has published a State of Java report based on telemetry from its own customers. Java 21 runs 40% of services, Java 17 runs 31%, and Java 25 is at 9%. Java 11 holds 9% and Java 8 holds 7%. Over 80% of Java services now run in containers. Spring has over 75% share.

Average p99 latency falls with each version: 230 ms on Java 8, 145 ms on Java 11, 83 ms on Java 17 and 64 ms on Java 21. The author suggests garbage collection as one cause. The default collector moved from Parallel to G1 between Java 8 and 11, and G1 changed considerably by Java 17. This is a suggestion, not a tested result.

The data comes from observed workloads, not surveys, but only from Datadog customers, so selection bias applies. Amazon Corretto and Eclipse Temurin make up about two thirds of JDK use. GraalVM native image is around 1%. Quarkus is second among modern frameworks, and over half its services handle 100k+ requests a day.

The report also says LLM use in Java services has tripled since January 2025. This is inferred from execution profiler code paths. The article does not say how many services this covers. The latency figures are averages across customers, so they do not show that upgrading alone would cut your own tail latency.
