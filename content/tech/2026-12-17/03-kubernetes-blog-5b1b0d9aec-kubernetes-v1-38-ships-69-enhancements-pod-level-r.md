---
id: 5b1b0d9aec
title: Kubernetes v1.38 ships 69 enhancements, pod-level resources and DRA partitions go stable
original_title: "Kubernetes v1.38: The Lotus of the Heart"
url: https://kubernetes.io/blog/2026/12/16/kubernetes-v1-38-release/
source: Kubernetes Blog
kind: blog
section: infrastructure
date: "2026-12-17"
published_at: "2026-12-16T00:00:00.000Z"
authors: []
comments: null
tags:
  - kubernetes
  - release
  - dra
  - scheduling
  - pod-resources
  - websockets
  - blog
why_read: >-
  The release post details all 69 enhancements, the LimitedSwap behaviour change, and the KEPs
  behind each feature.
rank: 3
interest_score: 7.7
depth_score: 7
novelty_score: 8
utility_score: 8
scored: true
model: glm-5.3
---

Kubernetes v1.38 arrived on 16 December 2026 with 69 enhancements, of which 12 graduated to stable, 28 to beta and 29 entered alpha. Pod-level resources and in-place pod-level resize are stable and enabled by default on Linux nodes, so a pod can hold one shared CPU, memory and hugepages budget in spec.resources and adjust CPU and memory requests and limits without recreating the pod. DRA partitionable devices are stable with the feature gate locked on, and WebSocket streaming for kubectl exec, attach, cp and port-forward has graduated too.

For capacity planning, DRA partitioning means a job can take a slice of a GPU instead of a whole card, and the scheduler keeps conflicting partitions from being co-allocated. In-place resize avoids pod restarts when resource needs change. If your nodes use LimitedSwap, read the swap behaviour change before upgrading. The WebSocket graduation also locks the corresponding API server and kubelet feature gates on.

On the beta track, workload-aware scheduling adds topology-aware scheduling, the CompositePodGroup API, reusable scheduling APIs for workload controllers, and Job integration through spec.scheduling. It remains opt-in. Two alpha features introduce Dynamic Pods through a pods/dynamic subresource. DynamicContainers allows adding and removing regular containers in eligible running Linux pods, aimed at AI agents that start containers for short-lived tasks, and DynamicNodeLocalEphemeralVolumes extends this to emptyDir, configMap and secret volumes.

Streaming list for informers also reaches stable, with the WatchList and WatchListClient gates locked on. Informers now open a watch fulfilled from the API server's watch cache and receive existing objects as a stream that ends with a bookmark event, instead of paging through etcd. The motivation is API server memory, since a handful of large list requests is enough to cause trouble in big clusters. The post cites a 5000-node scale test, but the latency figure is cut off in this excerpt.
