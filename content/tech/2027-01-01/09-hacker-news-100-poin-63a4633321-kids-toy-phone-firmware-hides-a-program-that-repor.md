---
id: 63a4633321
title: Kids' toy phone firmware hides a program that reports the SIM's IMSI and sends texts
original_title: A toy phone sold on Amazon had a hidden program in it to check in and send texts
url: https://aaddrick.com/blog/a-toy-phone-that-knows-how-to-phone-home
source: Hacker News (100+ points)
kind: community
section: security
date: "2027-01-01"
published_at: "2027-01-01T08:13:18.000Z"
authors:
  - felineflock
comments: https://news.ycombinator.com/item?id=51144190
tags:
  - firmware
  - teardown
  - supply-chain
  - security
  - mediatek
  - community
why_read: >-
  You get board photos, the patched-game firmware dump method, and how the check-in program behaves
  across six devices.
rank: 9
interest_score: 5.7
depth_score: 6
novelty_score: 7
utility_score: 4
scored: true
model: glm-5.3
---

A teardown of a children's toy phone sold on Amazon under the KOKODI brand, model PH05, found a hidden program in its firmware. The program reports the SIM card's IMSI to a server and sends text messages the server requests. It waits until the device has been switched on for a cumulative 20 days before its first check-in. The examined unit had counted just over nine. The same program appears in firmware for five other phones and seems to work in four, at least in an emulator.

The toy almost certainly cannot reach a network. The board has no SIM slot, no eSIM chip, no antenna and no 2G amplifier. The MediaTek MT2503C chip has no Wi-Fi, and Bluetooth is switched off in software. The finding matters less for this device than for what it shows about firmware provenance. Software copied from another product shipped with the hidden reporting code intact, and the same code sits in regular cell phones that do take a SIM.

The extraction method is the practical detail. Each game on the memory card ships with an MD5 sidecar that anyone can regenerate, so it proves nothing about who changed the file. The author patched a whack-a-mole clone so that finishing a round copied all 16 MB of firmware from the software chip to the card in 16 pieces, each reread and checksummed on the device. All 16 matched.

Only one unit was examined. It was never observed sending anything, and nobody monitored it for radio signals. The Amazon listing carried an Amazon's Choice badge, reported 800+ bought in the past month, and promises children no exposure to cyber dangers. The author has asked the Shadowserver Foundation for help and has messaged BLU.
