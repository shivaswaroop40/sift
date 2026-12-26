---
id: bcaa6a621e
title: AWS adds usage-based EBS volumes and synchronous multi-AZ replication
original_title: AWS Introduces Usage-Based EBS Storage and Multi-AZ Volumes
url: >-
  https://www.infoq.com/news/2026/12/aws-ebs-adaptive-volumes/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: InfoQ
kind: news
section: infrastructure
date: "2026-12-26"
published_at: "2026-12-26T05:09:00.000Z"
authors:
  - Renato Losio
comments: null
tags:
  - aws
  - ebs
  - storage
  - finops
  - multi-az
  - news
why_read: >-
  The original sets out the pricing model, the TRIM mechanics behind space reclamation, and where
  practitioners say the savings actually break even.
rank: 5
interest_score: 6.3
depth_score: 5
novelty_score: 7
utility_score: 7
scored: true
model: glm-5.3
---

AWS has added two EBS features. Adaptive Volumes, offered as gp3a and io2a, bill for the data actually stored rather than the capacity provisioned, while keeping the performance profile of gp3 and io2. Multi-AZ volumes synchronously replicate across two Availability Zones and give zero data loss on failover. Both work through the existing EBS APIs, but the two features cannot be combined, since Multi-AZ is offered only for gp3 and io2.

AWS claims savings of up to 50% for gp3a volumes larger than 250 GB against gp3, and up to 25% for io2a against io2. Consumption is visible through a new CloudWatch metric, VolumeConsumedBytes. For stateful EC2 workloads such as licensed databases, Multi-AZ volumes offer zero RPO without a clustered database. FinOps teams lose one of the oldest sources of cloud waste, oversized disks bought just in case.

Marc Olson, senior principal engineer at AWS, credits a decade of work on storage partitioning, Block Express and TRIM support for making usage-based billing possible. Filesystem deallocation lets EBS reclaim space when applications delete data. Cross-server ordering and snapshot tombstones keep that deallocation trustworthy from the filesystem down to S3. TRIM is now available for all volumes, so snapshot savings apply beyond Adaptive ones.

There are catches. TRIM is enabled by default only on new volumes, and existing ones need a one-time detach and reattach. Reclamation also depends on OS-level discard support, such as periodic fstrim on Linux. A Reddit commenter calculates that 250 GB is merely the break-even point for empty drives, with real savings starting at 500 GB where a 28% discount applies. Corey Quinn observes AWS is doing a remarkably poor job of articulating the costs.
