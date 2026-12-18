---
id: 7ab01e0b5f
title: Sender-side causal delivery drops O(n²) metadata but waits for acknowledgements
original_title: Enforcing causally-ordered message delivery on the sender’s side
url: >-
  https://decomposition.al/blog/2023/01/18/enforcing-causally-ordered-message-delivery-on-the-senders-side/
source: Lobsters
kind: community
section: systems
date: "2026-12-18"
published_at: "2026-12-17T23:59:52.000Z"
authors:
  - decomposition.al via gavinmorrow
  - decomposition.al via gavinmorrow
comments: https://lobste.rs/s/kmf9sr/enforcing_causally_ordered_message
tags:
  - distributed-systems
  - causal-order
  - message-delivery
  - protocols
  - community
why_read: >-
  You get a clear comparison of sender-side versus receiver-side causal delivery, including the
  deadlock case and the output buffer that avoids it.
rank: 10
interest_score: 6.7
depth_score: 7
novelty_score: 7
utility_score: 6
scored: true
model: glm-5.3
---

A blog post walks through Mattern and Fünfrocken's 1995 protocol for causal message delivery. The standard approach, from Raynal et al. in 1991, queues messages at the recipient until attached causal metadata marks them deliverable. Mattern and Fünfrocken invert this. Senders hold messages in an outgoing queue until they are safely sendable, and recipients deliver every message on arrival.

The receiver-side design has a scaling cost. In Raynal et al., the causal metadata attached to each message grows as O(n²) with n participants, and every process does bookkeeping to judge deliverability. The sender-side design needs no metadata at all, so participant count stops mattering. The price is latency. A sender must wait for an acknowledgement before its next send, which can be slower than delaying delivery at the destination.

There is a deadlock trap. If acknowledgements counted as ordinary messages, two processes sending to each other concurrently would each stall waiting for the other's ack. The fix is a per-process FIFO output buffer for ordinary messages. The buffer sends one message, waits for its acknowledgement, and only then dequeues the next. The author promises a fuller treatment of the latency trade-off later in the post.
