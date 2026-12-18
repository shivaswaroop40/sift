---
id: 82854a7072
title: Async fan-out of 2MB JSON payloads caused 500ms GC pauses after OpenShift migration
original_title: "Article: How Large JSON Payloads and Async Fan-Out Created GC Spikes During Performance Testing"
url: >-
  https://www.infoq.com/articles/large-json-payloads-async-fan-out-gc-spikes/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: InfoQ
kind: news
section: systems
date: "2026-12-18"
published_at: "2026-12-18T09:00:00.000Z"
authors:
  - Raju Challagundla
  - Dharma Gorja
comments: null
tags:
  - java
  - garbage-collection
  - concurrency
  - completablefuture
  - performance-testing
  - openshift
  - news
why_read: >-
  You get the full execution-flow breakdown, the pre-fix code, and the JVM and container settings
  that exposed the problem.
rank: 6
interest_score: 7
depth_score: 8
novelty_score: 6
utility_score: 7
scored: true
model: glm-5.3
---

A service migrated from WebSphere 8.5.5 on Java 8 virtual machines to Tomcat in OpenShift containers. Sustained load testing on JDK 21 with the Parallel collector, roughly 200 requests per second and a four gigabyte heap, produced garbage collection pauses of about 500 milliseconds and erratic p99 times. Each incoming request triggered three to five asynchronous downstream calls, each returning a roughly two megabyte JSON payload, all held in memory during aggregation.

The authors identify three compounding faults in the fan-out code. CompletableFuture.supplyAsync() was called without an executor, leaving task execution to ForkJoinPool.commonPool() on JDK 21. MDC context was applied but never cleared on pooled threads, so values could leak between requests. A non-thread-safe HashSet tracked tasks in a concurrent workflow. All three pass unit tests and low-traffic staging.

Two findings narrow the fix. Raising the heap to eight gigabytes, with a matching container memory limit, did not stop the instability. Attempts to switch to G1 failed because the container base image already specified Parallel GC, and specifying multiple collectors caused pod startup failures. The fix was an explicit executor, MDC clearing when context maps are null or empty, and a concurrent set for task tracking.

One caveat remains. Both the original and revised implementations retain parsed response DTOs during aggregation, so the memory cost of holding several two megabyte payloads at once is unchanged. The authors recommend reading GC logs alongside heap dumps to identify which objects are retained during asynchronous aggregation.
