---
id: 04db1e0ade
title: Kubernetes v1.38 promotes volume file UID fields to beta, on by default
original_title: "Kubernetes v1.38: A Better Way to Configure File Owner of Volume Files"
url: https://kubernetes.io/blog/2026/12/18/kubernetes-v1-38-atomic-write-volume-user-fields-beta/
source: Kubernetes Blog
kind: blog
section: infrastructure
date: "2026-12-19"
published_at: "2026-12-18T18:30:00.000Z"
authors: []
comments: null
tags:
  - kubernetes
  - volumes
  - pod-security
  - uid-ownership
  - beta
  - blog
why_read: >-
  The original shows the YAML for defaultUser and item-level user fields, with a worked example of
  how owner UIDs are resolved per file.
rank: 5
interest_score: 7
depth_score: 7
novelty_score: 7
utility_score: 7
scored: true
model: glm-5.3
---

Kubernetes v1.38 promotes the file user ownership fields for configMap, secret, downwardAPI and projected volumes to beta. The feature is enabled by default through the AtomicWriteVolumeUserFields feature gate. A defaultUser value at the volume level sets the owner UID for all data files at creation time. A user value on an individual item takes precedence over defaultUser for that file.

The change removes a common workaround. Files from these volumes were previously created owned by root, which fails software with strict ownership requirements such as MongoDB replica set key files and SSHD host keys. The usual fix was an initContainer running as root to chown files. That is impossible in clusters enforcing the restricted Pod Security Standard, where every container, including init containers and sidecars, must run as non-root and drop all capabilities.

Coverage is per volume, not cluster-wide. In the published example, a projected volume whose items omit the user field still produces root-owned files. Each volume and item therefore needs its own setting. The design is tracked as KEP-5936, and the Volumes documentation has a user ownership section.
