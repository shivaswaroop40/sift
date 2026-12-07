---
id: d767ccd04b
title: Intel marks Hyper-Threading delay erratum RPL081 as no silicon fix across Alder and Raptor Lake
original_title: Intel confirms hyper-threading flaw across multiple CPU generations
url: >-
  https://www.techpowerup.com/355512/intel-confirms-hyper-threading-flaw-across-multiple-cpu-generations-no-fix-planned
source: Hacker News (100+ points)
kind: community
section: systems
date: "2026-12-07"
published_at: "2026-12-06T07:53:47.000Z"
authors:
  - lucamark
comments: https://news.ycombinator.com/item?id=50781892
tags:
  - intel
  - hyper-threading
  - raptor-lake
  - errata
  - microcode
  - cpu
  - community
why_read: >-
  The article lists the affected product lines and the erratum reference, which helps if you run
  Alder Lake, Raptor Lake or Xeon E-2400 and 6300 machines. Intel's own document gives few details.
rank: 2
interest_score: 7.3
depth_score: 6
novelty_score: 8
utility_score: 8
scored: true
model: claude-sonnet-5-5
---

Intel published a document in late November describing erratum RPL081. With Hyper-Threading enabled, one logical thread may see delayed instruction execution when the other thread on the same core runs long-latency instructions under certain microarchitectural conditions. It covers 12th and 13th Gen Core, 14th Gen refresh parts, Core Series 1 and 2, Xeon E-2400 and Xeon 6300.

Every affected line is marked "No Fix". Intel says a BIOS mitigation may be possible, which implies a microcode update through firmware. It does not say which workloads are hit or how often. It says system software "may not behave as expected", which is vague.

Only systems with Hyper-Threading enabled are affected, so turning it off should avoid the problem. Intel does not list that as an official workaround. The write-up infers it. RPL081 joins a long list of Raptor Lake errata, including RPL063, the voltage request erratum from October 2024.
