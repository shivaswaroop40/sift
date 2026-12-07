---
id: 4e292d7d70
title: >-
  JDK 28 adds opt-in adaptive heap sizing to ZGC, with maximum heap defaulting to all physical
  memory
original_title: JEP 546 Lets ZGC Size Its Own Heap in JDK 28, Behind an Opt-In Flag
url: >-
  https://www.infoq.com/news/2026/12/jep-546-jdk-28/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: InfoQ
kind: news
section: languages-and-tools
date: "2026-12-07"
published_at: "2026-12-07T15:35:00.000Z"
authors:
  - A N M Bazlur Rahman
comments: null
tags:
  - java
  - zgc
  - jdk-28
  - garbage-collection
  - jvm
  - containers
  - news
why_read: >-
  You get the flag names, the new defaults and the caveats on a feature that changes how ZGC behaves
  in dense containers.
rank: 3
interest_score: 7
depth_score: 7
novelty_score: 7
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

JEP 546, Adaptive Heap Sizing for ZGC, has been integrated into JDK 28. It is enabled with -XX:+ZAdaptiveHeapSizing and is off by default. The policy decides heap size from available resources, the application's needs and the demands of neighbouring applications. It watches GC CPU usage and adjusts the heap to hold a target intensity, set with -XX:ZGCIntensity (default 5).

With the flag on, the default maximum heap becomes 100% of physical memory minus a small reserve, rather than 25%. Lower intensity values mean less frequent collection and less CPU, but more memory held. Higher values do the reverse. The JEP leaves the link between the value and real CPU use unspecified, so it may change in later releases.

Until now the ceiling was a static choice. -XX:SoftMaxHeapSize offered a soft limit, but picking both values well is hard when live-object volume shifts at runtime. Existing sizing options must keep working, so current command lines are unaffected. The flag is also required for the 2 MB initial heap behind JEP 545's startup and warmup gains.

The evidence is thin. The JEP's case study runs several applications in one container and shows the resource-sharing behaviour, but it is not evidence of production performance. A heap ceiling of all physical memory is a risk in Kubernetes, so memory limits need testing before anyone relies on it.
