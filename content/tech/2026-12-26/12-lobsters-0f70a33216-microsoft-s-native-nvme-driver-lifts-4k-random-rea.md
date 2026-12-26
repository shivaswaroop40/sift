---
id: 0f70a33216
title: Microsoft's native NVMe driver lifts 4K random reads 65% in Windows 11 tests
original_title: >-
  Microsoft to bring native NVMe driver to Windows 11, dramatically improving SSD performance and
  reducing CPU usage
url: >-
  https://www.tomshardware.com/pc-components/ssds/microsoft-to-bring-native-nvme-driver-to-windows-11-dramatically-improving-ssd-performance-and-reducing-cpu-usage-new-driver-ships-alongside-improvements-for-slc-drives-to-windows-insiders
source: Lobsters
kind: community
section: systems
date: "2026-12-26"
published_at: "2026-12-25T15:02:41.000Z"
authors:
  - tomshardware.com via nemoralis
  - tomshardware.com via nemoralis
comments: https://lobste.rs/s/smlvwl/microsoft_bring_native_nvme_driver
tags:
  - nvme
  - windows-11
  - ssd
  - storage
  - drivers
  - benchmarks
  - community
why_read: >-
  The original includes StorageReview's full benchmark table and details of the FMS talk behind the
  driver's rollout.
rank: 12
interest_score: 5.3
depth_score: 4
novelty_score: 7
utility_score: 5
scored: true
model: glm-5.3
---

Microsoft is bringing a native NVMe driver to Windows 11, targeting Canary channel Insider builds numbered 29500 or higher. Until now Windows translated NVMe requests into SCSI blocks through a software bridge, which undercut the multi-queue design of modern NVMe controllers and added CPU overhead. StorageReview measured 4K random reads rising from 6.1 to 10.058 GiB/s with the native driver, a 64.89% gain, alongside lower latency and CPU usage across the board.

The server version of the driver, shipped in Windows Server about a year ago, cut CPU usage by up to 47% and lifted random read performance by up to 78%. Client benchmarks using a ported copy have been positive too. One user reported random write gains of up to 22%, and another saw gains as high as 85% with a Crucial T705 4TB SSD. Microsoft plans to stay compliant with the NVMe 2.0 specification.

The timeline may have slipped. Greg Garbern, a principal software engineering manager at Microsoft, said at the Future of Memory and Storage conference in August that the driver would reach Canary builds later this year at 29500 or above. Microsoft has since passed the 29700 range, so the client rollout appears delayed. Microsoft had earlier blocked a registry tweak that let users enable the server driver on consumer Windows.

Microsoft is also making Windows more aware of dynamic SLC caching. The SSD controller manages the cache, but Windows must send the right TRIM commands so the controller knows which blocks in the pool are empty. The plan is to use Dataset Management hints, metadata tags defined in the NVMe spec, to group data and cut write amplification during garbage collection.
