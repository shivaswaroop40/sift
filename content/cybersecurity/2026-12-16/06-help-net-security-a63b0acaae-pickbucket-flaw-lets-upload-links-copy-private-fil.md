---
id: a63b0acaae
title: PickBucket flaw lets upload links copy private files on 30+ S3-compatible products
original_title: Act Security uncovers PickBucket flaw in 30+ S3-compatible storage products
url: https://www.helpnetsecurity.com/2026/12/15/act-security-pickbucket-flaw/
source: Help Net Security
kind: news
section: vulnerabilities
date: "2026-12-16"
published_at: "2026-12-15T14:00:18.000Z"
authors:
  - Industry News
comments: null
tags:
  - pickbucket
  - s3-compatible
  - presigned-urls
  - object-storage
  - minio
  - least-privilege
  - news
why_read: >-
  The original lists every affected product with its fixed version, shows the exact request that
  triggers the copy, and explains why routine testing missed the gap.
rank: 6
interest_score: 7.3
depth_score: 7
novelty_score: 8
utility_score: 7
scored: true
model: glm-5.3
---

Act Security has disclosed PickBucket, a flaw in more than 30 S3-compatible storage products including MinIO, Supabase Storage, CoreWeave, Lambda and Gcore. An attacker takes a legitimate presigned upload URL and adds the x-amz-copy-source header naming a private file. Vulnerable systems check only the destination address in the signature, never the copy label, so the copy runs with the signing key's full permissions. In the company's demo, a link signed for a profile photo pulled payroll.csv from a folder named internal-secrets. Amazon's own S3 rejects the request.

The blast radius depends on the signing key. Act Security says the exposure could cover an entire bucket or reach other buckets wherever that key has access. September 2026 vendor alerts produced five CVEs, and more than a dozen projects have shipped fixes, including Supabase Storage in v1.89.10. Still unfixed are open-source MinIO, whose upstream archived the project in 2026, NooBaa in Red Hat OpenShift Data Foundation, the JuiceFS S3 gateway, CubeFS, libreFS and Samsung dss-minio. Patched MinIO copies come from Storj, pgsty Silo, Chainguard and otterio.

The gap spread through shared code. MinIO, with more than 1.8 billion pulls on Docker Hub, is the largest affected product, and its signature-checking code appears in most of the others. Eleven separately written code bases across six languages share the flaw. S3 has no formal standard, so vendors build from Amazon's client-facing documentation and test against real apps, which almost never send the copy label. In Ceph and OpenStack Swift, a related upload link accepted the similar X-Copy-From label.

Scoping the signing key stopped the attack in testing. On a vulnerable MinIO server, Act Security limited the key to a single user's folder, and the copy request failed with a 403. The bug was still present, but the key could no longer reach anyone else's files. Teams running products without a patch should restrict the key behind their upload links to the access each upload actually needs.
