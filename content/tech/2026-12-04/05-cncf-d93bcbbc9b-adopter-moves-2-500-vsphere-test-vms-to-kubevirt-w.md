---
id: d93bcbbc9b
title: >-
  Adopter moves 2,500 vSphere test VMs to KubeVirt while keeping IPMI provisioning through
  KubeVirtBMC
original_title: "Rebuilding a 2,500-VM test lab on KubeVirt: Keeping IPMI provisioning with KubeVirtBMC"
url: https://www.cncf.io/blog/2026/12/03/rebuilding-2500-vm-test-lab-on-kubevirt/
source: CNCF
kind: blog
section: infrastructure
date: "2026-12-04"
published_at: "2026-12-03T12:30:00.000Z"
authors:
  - Anish Bista (CNCF Golden Kubestronaut)
  - Yan Zhu
  - Zespre Chang (KubeVirtBMC Maintainers)
comments: null
tags:
  - kubevirt
  - kubevirtbmc
  - metal3
  - vsphere-migration
  - ipmi
  - forklift
  - blog
why_read: >-
  You get a phased in-place migration plan, the per-VM BMC architecture, and the IPMI coverage
  caveat to check if your tests depend on out-of-band management.
rank: 5
interest_score: 6.7
depth_score: 7
novelty_score: 6
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

An unnamed engineering organisation moved about 2,500 test VMs across roughly 10 vSphere clusters and 300 hosts onto KubeVirt. Metal3 (Ironic) still provisions the VMs over IPMI lanplus. KubeVirtBMC replaces VirtualBMC, and Forklift migrates the VMs and disks. The authors, who maintain KubeVirtBMC, say only the BMC address and credentials changed in each BareMetalHost.

The migration ran in place on the same hardware, not as a big-bang cutover. A first group of hosts left vSphere to bootstrap Kubernetes. Each accepted batch of migrated VMs then freed more hosts for the new cluster. Each batch had to pass workload and BMH management acceptance before the next began.

Moving VMs and disks alone would have broken every BMH, because each one loses its BMC endpoint. The team split the problem in two. Forklift moves the workloads, and KubeVirtBMC recreates a virtual BMC per VM through a declarative VirtualMachineBMC resource, backed by a pod and a NodePort Service.

The authors caution that equivalence means the same external model, not identical internals or full IPMI command coverage. They advise checking the exact command set your tooling uses before go-live. The post comes from the project's own maintainers and the adopter is not named.
