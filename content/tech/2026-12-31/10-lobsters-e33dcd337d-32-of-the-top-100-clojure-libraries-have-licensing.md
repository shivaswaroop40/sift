---
id: e33dcd337d
title: 32 of the top 100 Clojure libraries have licensing or provenance gaps
original_title: 32 of the top 100 Clojure projects have licensing or provenance gaps
url: https://tomekw.com/clojure-licensing-gaps/
source: Lobsters
kind: community
section: industry
date: "2026-12-31"
published_at: "2026-12-30T15:06:20.000Z"
authors:
  - tomekw.com by tomekw
  - tomekw.com by tomekw
comments: https://lobste.rs/s/7lniyd/32_top_100_clojure_projects_have
tags:
  - clojure
  - licensing
  - provenance
  - clojars
  - dependencies
  - supply-chain
  - community
why_read: >-
  The original names each affected library with its download count and the exact metadata gap behind
  it.
rank: 10
interest_score: 6
depth_score: 6
novelty_score: 7
utility_score: 5
scored: true
model: glm-5.3
---

An audit of the 100 most downloaded libraries on Clojars found 32 with licensing or provenance gaps. The author pulled the rankings from the Clojars stats API and checked each project's declared licence against its LICENSE file and POM source metadata. crypto-equality, at 44.8 million downloads, declares EPL-1.0 but ships no LICENSE file. prismatic/schema, at 28.3 million downloads, declares EPL-1.0 but is distributed under EPL-1.0 and CC-BY-SA-3.0.

These are exactly the fields an automated provenance tool reads. A POM with no SCM URL, as with the deprecated clj-time at 41.2 million downloads, or an invalid one, as with slingshot, means the declared licence cannot be verified against the actual source. The author notes the stakes are higher now that coding agents add dependencies to deps.edn without a human reading the terms.

The most common failure is a licence mentioned only in the README with no LICENSE file. Fourteen libraries fall into that group, including nrepl and cider-nrepl. Seven, including buddy-core and manifold, declare a licence but give no source link. org.clojars.brenton/google-diff-match-patch, at 14.1 million downloads, declares neither licence nor source, and the author could not find its code on GitHub.

The author contacted some maintainers before publishing and frames the exercise as an effort to improve provenance in the Clojure ecosystem rather than to assign blame. The post will be updated as gaps are addressed, so the count should fall over time.
