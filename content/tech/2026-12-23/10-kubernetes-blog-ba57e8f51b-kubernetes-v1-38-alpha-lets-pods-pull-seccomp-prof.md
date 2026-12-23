---
id: ba57e8f51b
title: Kubernetes v1.38 alpha lets pods pull seccomp profiles from OCI registries
original_title: "Kubernetes v1.38: Seccomp profiles from OCI registries (alpha)"
url: https://kubernetes.io/blog/2026/12/22/kubernetes-v1-38-seccomp-profiles-from-oci-registries-alpha/
source: Kubernetes Blog
kind: blog
section: infrastructure
date: "2026-12-23"
published_at: "2026-12-22T18:30:00.000Z"
authors: []
comments: null
tags:
  - kubernetes
  - seccomp
  - oci
  - container-runtime
  - security
  - blog
why_read: >-
  The original gives the API fields, pull and merge mechanics, failure events, and an ORAS command
  for publishing your own profile.
rank: 10
interest_score: 6.3
depth_score: 6
novelty_score: 7
utility_score: 6
scored: true
model: glm-5.3
---

Kubernetes v1.38 adds an alpha feature, behind the SecurityProfileOCI feature gate, that lets a Pod fetch its seccomp profile from an OCI registry the same way it fetches container images. The seccompProfile type is set to OCI and oci.ref points at a published profile. The reference must be pinned by a sha256, sha384 or sha512 digest, and the API server rejects tags. Before creating the sandbox, the kubelet asks the runtime to pull the profile through a new CRI call, PullSecurityProfile, using the Pod's image pull credentials.

A Localhost profile must exist as a file on every node that might run the Pod. Getting it there means baking it into the node image, copying it with a privileged DaemonSet, or running the Security Profiles Operator. A registry profile instead sits next to the application images. It is versioned, can be signed and mirrored with the same tools, and is pulled with the same credentials. Digest pinning means the Pod spec names exactly one profile.

The runtime does not load the pulled profile as is. It merges the profile with a base profile by intersection, so an operation is allowed only if both profiles allow it. A registry profile can make a workload stricter, never looser. The base defaults to the runtime's seccomp profile, or can be set explicitly with oci.baseProfile. CRI-O merges with the security-profiles-merger library, logs a warning naming what the base took away, and counts constrained merges in a metric.

The feature is alpha. It needs the gate on the API server and the kubelet, plus runtime support. CRI-O supports it from v1.38 and containerd support is in progress. Nodes declare the capability through Node Declared Features, and the scheduler places these Pods only on capable nodes. If none qualifies, the Pod stays Pending. A failed pull also leaves the Pod Pending, with backoff retries, while an invalid artifact fails outright with SecurityProfileRejected. The kubelet garbage-collects unreferenced profiles after imageMaximumGCAge, which defaults to zero and is off.
