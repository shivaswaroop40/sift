---
id: 6c6f6e527e
title: Missing CC resistors and one-sided USB 3 lanes explain broken USB-C gear
original_title: Down the USB-C rabbit hole
url: https://chuck.is/usb-c/
source: Hacker News (100+ points)
kind: community
section: systems
date: "2026-12-31"
published_at: "2026-12-30T17:21:28.000Z"
authors:
  - speckx
comments: https://news.ycombinator.com/item?id=51121362
tags:
  - usb-c
  - hardware
  - spec-compliance
  - adapters
  - rf-interference
  - community
why_read: >-
  You will learn the exact spec violations behind flaky USB-C gear, from missing CC resistors to USB
  3 RF interference, and how to spot them.
rank: 11
interest_score: 5.7
depth_score: 7
novelty_score: 5
utility_score: 5
scored: true
model: glm-5.3
---

A cheap USB-C powered Ethernet switch bought on Amazon only worked with USB-C to USB-A cables. The cause was a missing pair of 5.1 kΩ CC resistors at the receptacle. A compliant USB-C power source withholds power until it detects those resistors, so the switch never received any. USB-A ports supply 5 V unconditionally, which is why the A-to-C cable worked.

The same pattern hits adapters. USB-C female to USB-A male adapters are prohibited by the spec, but passive versions wire only one of the socket's two USB 3 lane sets. One plug orientation gives 5 Gbps, the other falls back to USB 2.0 at 480 Mbps. The author's gigabit Ethernet dongle ran near 300 Mbps for months because its adapter sat in the wrong orientation.

Fixing that exposed a second fault. Once the hub ran at USB 3 speeds, it radiated interference in the 2.4 GHz band and a nearby wireless keyboard began dropping out. Intel has documented this effect. The post also flags USB-C splitters, extension cables and couplers as out of spec, and notes multi-port chargers that claim 100 W but deliver 65 W per port and briefly cut power while renegotiating.

One further hazard comes from stacking adapters. A C-socket-to-A-plug adapter on a C-to-A cable creates an A-to-A cable, which ties two 5 V sources together and can damage a port, a charger or a motherboard. USB-C 3.2 Gen 2 cables are also recommended to stay under one metre to guarantee data speeds.
