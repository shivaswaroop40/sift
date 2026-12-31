---
id: 797e45fb90
title: Uber moved 750 petabytes to Google Cloud without stopping production
original_title: Uber Migrates its Huge Data Lake to the Cloud Without Halting Production
url: >-
  https://www.infoq.com/news/2026/12/uber-data-lake-migration/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: InfoQ
kind: news
section: infrastructure
date: "2026-12-31"
published_at: "2026-12-30T17:00:00.000Z"
authors:
  - Sergio De Simone
comments: null
tags:
  - uber
  - data-lake
  - google-cloud
  - hadoop
  - cloud-migration
  - hdfs
  - news
why_read: >-
  You get the full Cloudlake design, its consistency mechanisms, and the HDFS-to-GCS compatibility
  work behind the 99% pipeline figure.
rank: 2
interest_score: 7
depth_score: 7
novelty_score: 7
utility_score: 7
scored: true
model: glm-5.3
---

Uber has finished a three-year migration of its 750-petabyte on-premises Hadoop data lake to Google Cloud Platform without stopping production. It also moved 1.5 million CPU cores, and about 99% of pipelines migrated without changes to their ownership. Constraints were strict. Each of seven on-premises zones had to be fully migrated before decommissioning, spend had to stay within budget across both environments, cross-environment bandwidth was limited, and every workload had to stay up with only bounded data delays.

The transferable part is the hybrid design, not the petabyte count. Uber built Cloudlake, an architecture treating on-premises and cloud as one logical lake. Cloud datasets were not replication targets; workloads produced new data there, and dependencies crossed the boundary in both directions. Four pillars held it up. A unified namespace hid dataset location from applications. Federated metadata spanned two Apache Hive Metastores. Selective replication weighed access patterns, bandwidth, storage costs and consistency needs. Single write authority gave each dataset one writable environment, preventing conflicting updates.

Consistency relied on three mechanisms. Uber monitored replication health and routed queries to environments with fresh enough data. It avoided local copies, letting workloads read directly across environments. It delayed ETL pipelines until upstream datasets were healthy. The harder problem was semantic. HDFS and GCS differ in object model, write semantics and path conventions, and thousands of pipelines carried years of hardcoded HDFS assumptions. Uber answered with optimised Spark committers, Private Service Connect networking, and a path translation service mapping HDFS paths to GCS locations.

Two caveats stand. Commenters on X questioned the business case, arguing Uber published no figures for savings and that its on-premises infrastructure must have been cheaper. One noted that migrations stall on the untouched 1%, jobs with no owner that something downstream quietly depends on. For smaller teams the lesson is narrower. With a few hundred tables and a night to pause, stopping jobs, copying data, comparing counts and restarting beats running two systems as one.
