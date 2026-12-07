---
id: 762ae97690
title: >-
  Docusign moved its 300TB SQL Server estate to Azure after hardware lead times broke its sharding
  plan
original_title: Hardware shortages saw Docusign shift 300TB from on-prem to the cloud
url: >-
  https://www.theregister.com/off-prem/2026/12/07/hardware-shortages-saw-docusign-shift-300tb-from-on-prem-to-the-cloud/5314896
source: The Register
kind: news
section: infrastructure
date: "2026-12-07"
published_at: "2026-12-07T05:50:29.000Z"
authors:
  - Simon Sharwood
comments: null
tags:
  - docusign
  - azure
  - sql-server
  - sharding
  - cloud-migration
  - on-prem
  - news
why_read: >-
  Meier's post gives a candid account of why scale-up hit a wall, what sharding demands
  operationally, and the cost of unpicking long-standing cross-table joins.
rank: 6
interest_score: 6.7
depth_score: 6
novelty_score: 7
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

Docusign has moved its eSignature service from its own data centres to Azure. Senior principal engineer Josh Meier says the main reason was that the company could not reliably buy hardware. Its core database, DSDB, runs on SQL Server and holds over 300TB across five sites. Adding cores had stopped helping, and tuning bought only quarters.

The planned fix was horizontal sharding, which assumes you can add a shard when one runs hot. On-prem, a new shard means a purchase order, rack space, power, and months of lead time, with capacity forecast about a year ahead. Supply chain problems made those lead times longer and less predictable.

Microsoft built a custom Azure SQL Server SKU for Docusign, but it could not initially cope. The IOPS load had to fall before failover was considered safe. Docusign split DSDB vertically and by envelope, then migrated in two steps. Fifteen years of SQL-level joins across envelope and user tables had to move into the application layer.

Meier says the move was not about cost. Cloud is usually not cheaper for an unchanged enterprise application, and the bill went up. Most savings depend on work still unfinished. The post does not say whether the 15-minute downtime target per migration was met. Two follow-up posts are promised.
