---
id: 72d591303e
title: VMware patches ESX VM escape, two more 9.3 flaws and a 9.9 Kubernetes bug
original_title: Three critical VMware vulns allow attackers to execute code on the host
url: >-
  https://www.theregister.com/virtualization/2026/12/18/three-critical-vmware-vulns-allow-attackers-to-execute-code-on-the-host/5317592
source: The Register
kind: news
section: security
date: "2026-12-18"
published_at: "2026-12-18T06:11:16.000Z"
authors:
  - Simon Sharwood
comments: null
tags:
  - vmware
  - security
  - vm-escape
  - esx
  - kubernetes
  - virtualization
  - news
why_read: >-
  The advisory lists affected VMware products, the 3D graphics workaround and the upstream
  Kubernetes versions that close the 9.9-rated flaw.
rank: 8
interest_score: 7
depth_score: 6
novelty_score: 8
utility_score: 7
scored: true
model: glm-5.3
---

VMware has patched three 9.3-rated flaws that allow code execution on the host. The worst, CVE-2026-149556, is a VM escape in ESX, Cloud Foundation, Workstation and Fusion, caused by out-of-bounds memory access in the virtual SVGA device. It only affects VMs with 3D graphics enabled and needs local admin privileges on the guest. The other two hit Workstation and Fusion only. One is a heap overflow in the Plan 9 Filesystem Protocol, disabled by default. The other sits in the VMXNET3 adapter, and no other vNIC is affected.

A VM escape is the worst case for anyone running untrusted or multi-tenant guests, so ESX and Cloud Foundation shops should patch first. The interim workaround is disabling 3D graphics, but VMware warns this needs a guest operating system reboot on every VM with 3D enabled. VMware acknowledges the pre-holiday timing of the advisory is "not optimal".

VMware also addressed CVE-2026-126533, a 9.9-rated Kubernetes flaw in vSphere Supervisor, Data Services Manager, vSphere Kubernetes, Cloud Foundation, vSphere Foundation and Telco Cloud Platform. The bug sits in kube-controller-manager and k8s.io/client-go and exposes the garbage collector's privileged service account, granting cluster-wide access across every namespace of an affected cluster and any clusters it manages. The Kubernetes project advises upgrading to patched kube-controller-manager and k8s.io/client-go v0.37.4. VMware's own mitigation notes are only visible to licensed customers.
