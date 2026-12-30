---
id: 977ca97af6
title: Actor isolation and Sendable checks cannot stop stale session data in Swift apps
original_title: "Article: When Swift Actors Are Not Enough: Preventing Stale Results and Cancellation Races"
url: >-
  https://www.infoq.com/articles/swift-concurrency-stale-results-cancellation-races/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: InfoQ
kind: news
section: languages-and-tools
date: "2026-12-30"
published_at: "2026-12-30T09:00:00.000Z"
authors:
  - Abhishek Gang Deb
comments: null
tags:
  - swift
  - concurrency
  - actors
  - cancellation
  - sendable
  - news
why_read: >-
  A worked Swift example of the isolation, lifetime, and commit-authority contracts that keep a late
  response from an old session off the screen.
rank: 6
interest_score: 6.3
depth_score: 7
novelty_score: 6
utility_score: 6
scored: true
model: glm-5.3
---

An InfoQ article by Abhishek Gang Deb argues that Swift's actor isolation and Sendable checking cannot by themselves stop an app showing stale data. The worked example is a dashboard that shares one in-flight request for an account snapshot between two panels. The user signs out, starts a new session, and a late response from the earlier session arrives. Every entity can be actor-isolated and every value can conform to Sendable, yet accepting that response still displays the wrong session's data.

The article splits the problem into three contracts. Isolation decides who may access mutable state. Lifetime decides who owns an operation and who may stop it. Commit authority decides whether a result still belongs to the current request and session. Swift's checking covers isolation; the other two are design decisions. Actor state must be revalidated after suspension, and session and flight identities stop obsolete work from completing a replacement request. Compiler acceptance and happy-path success do not establish application-level correctness.

A Swift version number alone does not say where an async function will run. With NonisolatedNonsendingByDefault in Swift 6.2, a nonisolated async function generally stays on its caller's actor, so moving expensive parsing into a plain async helper creates no execution boundary. The @concurrent attribute forces a switch away from that actor, but grants no dedicated thread and does not make synchronous work preemptible. Cancellation checks around a synchronous decode cannot interrupt it halfway. A blocking legacy call still needs an async adapter; a blocked thread can stall the shared pool.

The fix adds a fresh epoch UUID to the account ID in each session identity, so a new sign-in starts a new epoch and a late response from an old one loses authority to update the screen. The epoch is a local freshness marker, not a credential. A request key decides whether two callers share one in-flight task; the sample keys on account ID alone, while real apps should include tenant, query, currency, or locale. A caller can stop waiting without cancelling shared work, which needs an explicit owner and a cancellation state machine.
