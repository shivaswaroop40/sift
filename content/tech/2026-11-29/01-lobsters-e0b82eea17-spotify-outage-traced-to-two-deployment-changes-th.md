---
id: e0b82eea17
title: Spotify outage traced to two deployment changes that reset autoscaled replica counts
original_title: "Spotify September Outage: What we learnt"
url: https://engineering.atspotify.com/2026/11/september-29-outage-incident-report-what-we-learnt
source: Lobsters
kind: community
section: infrastructure
date: "2026-11-29"
published_at: "2026-11-28T16:00:29.000Z"
authors:
  - engineering.atspotify.com via jonathannen
  - engineering.atspotify.com via jonathannen
comments: https://lobste.rs/s/tz1uyv/spotify_september_outage_what_we_learnt
tags:
  - incident-report
  - kubernetes
  - argo-cd
  - autoscaling
  - thundering-herd
  - spotify
  - community
why_read: >-
  You get a timeline and a clear account of how a diff-exclusion rule combined with a workload type
  change to defeat an autoscaler, plus the recovery mistakes that prolonged it.
rank: 1
interest_score: 7.7
depth_score: 7
novelty_score: 8
utility_score: 8
scored: true
model: claude-sonnet-5-5
---

Spotify says its 29 September outage came from two deployment-system changes that were tested separately but conflicted together. One moved services from Kubernetes Deployments to Argo Rollouts in test. The other changed which fields are excluded from the automated diff. The result was that the minReplicas field was set on every sync, overriding the autoscaler.

The login service was among those affected. Its replica count was forced down, instances failed, and token re-issuing drove traffic to about 200 times the pre-incident level at the start of recovery. The first manual scale-up did not allow for this. Most regions recovered by 16:30 UTC. One European region took until 19:34 UTC.

Spotify lists several contributing factors. The automation kept reapplying the faulty configuration and slowed manual recovery. It was hard to tell whether crashes caused capacity loss or the reverse. A concurrent large deployment added competing theories. Load shedding also meant overloaded services under-reported incoming traffic.

Planned fixes include stopping automation from overwriting autoscaler-managed replicas, simpler controls to pause deployments, better guidance for restoring traffic gradually, and improved load shedding and metrics. The report gives no detail on how the minimum replica count will change.
