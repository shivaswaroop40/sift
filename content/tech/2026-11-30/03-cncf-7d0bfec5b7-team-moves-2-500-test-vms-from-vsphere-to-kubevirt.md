---
id: 7d0bfec5b7
title: Team moves 2,500 test VMs from vSphere to KubeVirt in place, using KubeVirtBMC to keep IPMI
original_title: "Leaving vSphere behind: Rebuilding a 2,500-VM test lab on KubeVirt with KubeVirtBMC"
url: >-
  https://www.cncf.io/blog/2026/11/30/leaving-vsphere-behind-rebuilding-a-2500-vm-test-lab-on-kubevirt-with-kubevirtbmc/
source: CNCF
kind: blog
section: infrastructure
date: "2026-11-30"
published_at: "2026-11-30T12:30:00.000Z"
authors:
  - Anish Bista (CNCF Golden Kubestronaut)
  - Yan Zhu
  - Zespre Chang (KubeVirtBMC Maintainers)
comments: null
tags:
  - kubevirt
  - vsphere
  - migration
  - metal3
  - kubevirtbmc
  - forklift
  - blog
why_read: >-
  You get a concrete phased plan for a hardware-neutral vSphere exit, including the BMC replacement
  step that is easy to miss.
rank: 3
interest_score: 6.7
depth_score: 7
novelty_score: 6
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

An unnamed engineering organisation rebuilt its test lab on Kubernetes after vSphere moved to subscription licensing. It ran about 10 team-owned clusters, roughly 300 hosts and 2,500 test VMs. Its tests used VirtualBMC to manage VMs over IPMI, with Metal3 (Ironic) treating them as bare metal through BareMetalHost resources.

The team split the job in two. Forklift moves the VMs and disks. KubeVirtBMC, a Kubernetes operator, creates a virtual BMC for each VM as a pod and NodePort Service, translating IPMI lanplus commands into KubeVirt API calls. Metal3 BMH records stay the same, apart from the BMC address and credentials.

The migration ran in place on the same hardware, not as a big-bang cutover. A first group of hosts left vSphere to bootstrap Kubernetes. Each accepted batch of VMs freed more hosts to join the cluster. Each batch had to pass workload and BMH management checks before the next began.
