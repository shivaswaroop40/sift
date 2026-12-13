---
id: 05e4e8acac
title: MediaTek mt_wifi driver flaws allow WPA2 and WPA3 authentication bypass over the air
original_title: >-
  MediaTek mt_wifi AP driver: WPA2/WPA3 authentication bypass, SAE key recovery, pre-auth DoS, and
  more
url: https://www.openwall.com/lists/oss-security/2026/12/12/5
source: Lobsters
kind: community
section: security
date: "2026-12-13"
published_at: "2026-12-13T07:51:39.000Z"
authors:
  - openwall.com via freddyb
  - openwall.com via freddyb
comments: https://lobste.rs/s/jcu79h/mediatek_mt_wifi_ap_driver_wpa2_wpa3
tags:
  - wifi
  - security
  - mediatek
  - wpa3
  - routers
  - disclosure
  - community
why_read: >-
  You get the full attack mechanics, the 47 further fuzzing findings, and links into published
  copies of the driver source.
rank: 1
interest_score: 7.7
depth_score: 8
novelty_score: 8
utility_score: 7
scored: true
model: glm-5.3
---

A researcher has published, without prior vendor coordination, a set of flaws in MediaTek's proprietary mt_wifi access point driver. The attacks were run over the air against the author's GL.iNet GL-MT6000 on firmware 4.11.4, from a device that did not know the Wi-Fi password. The headline issue is an authentication bypass on WPA2-PSK and on WPA3-only networks with PMF required, completing a 4-way handshake with a PMK of 32 zero bytes after 32 to 40 guesses and ending in a DHCP lease.

mt_wifi ships in the stock firmware of GL.iNet, ASUS, Xiaomi, TP-Link, Cudy and other routers. None of the firmware images the author examined fixes the authentication bypass, the stale-login variant, the SAE key recovery, the pre-authentication reboots or the PMF bypass. The practical fix for many devices is to move to OpenWrt and the open source mt76 driver, which runs authentication through hostapd instead of in the kernel.

The WPA3 break is passive. RandomByte() is a 32-bit LFSR seeded once from jiffies; the AP's SAE rand and mask are 64 consecutive output bytes, and their sum is sent in the clear as the commit scalar. Exhausting all 2^32 states takes about 10 seconds and yields the PMK of a captured WPA3 login without the password. The same generator was already known from WPS pixie dust attacks.

The write-up lists 47 further issues found by fuzzing the driver in emulation and by reading the binary, 17 of them memory safety bugs. Some match CVEs MediaTek has published, including CVE-2025-20674 for unauthenticated frame injection, whose fix is in MediaTek's 7.6.7.3 source but in none of the 7.6.x firmware images the author examined.
