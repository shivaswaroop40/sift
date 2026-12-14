---
id: ae335fb8d6
title: Cloudflare cuts peak DNS build memory 85% with targeted zone rebuilds
original_title: Cloudflare Cuts DNS Build Delay and Memory Use with Targeted Zone Builds
url: >-
  https://www.infoq.com/news/2026/12/cloudflare-targeted-dns-builds/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: InfoQ
kind: news
section: infrastructure
date: "2026-12-14"
published_at: "2026-12-14T20:53:00.000Z"
authors:
  - Mark Silvester
comments: null
tags:
  - dns
  - cloudflare
  - kafka
  - memory
  - performance
  - news
why_read: >-
  The original engineering post details the planner, the Kafka offset handling and the
  mirror-and-compare rollout Cloudflare used to validate targeted builds.
rank: 3
interest_score: 6.7
depth_score: 7
novelty_score: 7
utility_score: 6
scored: true
model: glm-5.3
---

Cloudflare has extended its DNS Zone Builder so that some zone-setting changes no longer trigger a full zone rebuild. A planner uses changed-field information from the event producer to pick the smallest safe build, and a unified scheduler merges queued work for the same zone. Peak working-set memory fell 85%, from 79 GiB to 12 GiB, while average use fell from 49 GiB to 7 GiB.

Zone settings such as enabling Universal SSL can change CAA records at the apex without touching other records, yet previously forced a full rebuild. Before executing a plan, the builder re-reads current settings and publication state, since both may have changed while the event sat in the queue. The scheduler tracks Kafka acknowledgements separately, so builds can finish out of order while the committed offset advances only when earlier messages on that partition have finished.

In a 24-hour measurement, 92.95% of builds avoided a full rebuild, and Cloudflare estimated full builds fell by about 40%. The largest p99 delay spike fell from 14.6 minutes to 1.21 minutes in a side-by-side run on the same events. Later tuning of rebuild intervals and the replica-lag buffer brought the median from about 7.7 to 3.3 seconds. Both measures stop at the Quicksilver write, before global distribution. Validation ran a mirror against a separate Quicksilver environment, with a comparer sampling 20% of zones.

Full builds remain. They reconstruct desired state without knowing what changed and are cheap for small zones. Above a fixed record-count threshold a full build cannot finish in memory, so the system rebuilds the apex, shared metadata and the names identified by queued events. Restarts may replay completed work, a trade-off Cloudflare chose deliberately over losing a change.
