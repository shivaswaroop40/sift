---
id: 99cdbab123
title: Asahi Linux traces speakersafetyd crashes to a TAS2770 I2S clock edge bug
original_title: "Asahi Linux Progress Report: Linux 7.4"
url: https://asahilinux.org/2026/12/progress-report-7-4/
source: Lobsters
kind: community
section: systems
date: "2026-12-27"
published_at: "2026-12-27T09:33:17.000Z"
authors:
  - asahilinux.org via hugoarnal
  - asahilinux.org via hugoarnal
comments: https://lobste.rs/s/ms8hdi/asahi_linux_progress_report_linux_7_4
tags:
  - linux
  - asahi-linux
  - drivers
  - i2s
  - apple-silicon
  - community
why_read: >-
  The full report covers the I2S fix, the M5 DeviceTree and M3 CPU operating point submissions, and
  the MSR block in Apple's video pipeline.
rank: 5
interest_score: 6.3
depth_score: 8
novelty_score: 7
utility_score: 4
scored: true
model: glm-5.3
---

Asahi Linux's progress report for Linux 7.4 details a speaker driver bug uncovered after enabling 96 kHz playback. On the M1 MacBook Air and the 13-inch M1 MacBook Pro with Touch Bar, which use TI's TAS2770 amplifier, the driver left the I2S transmit edge at its reset default. With an inverted bit clock, transmit and receive landed on the same edge. Voltage and current sense frames filled with 1s and speakersafetyd crashed. The fix is merged upstream for 7.4 and has shipped downstream since 7.3.7.

The failure is a textbook latent interface bug. The wrong transmit edge was present all along but happened to work at lower sample rates. Doubling the rate shifted the timing until the sense frames read as all 1s. Raising clock speeds on hardware that only ever worked by coincidence will surface this class of defect.

The report also covers upstreaming work. Initial DeviceTrees for M5 family machines now boot to a framebuffer. CPU operating point data for M3 SoCs has been submitted, which feeds energy-aware scheduling and frequency control. Speaker playback now reaches 96 kHz and the headset jack 192 kHz, removing most resampling and improving latency and quality.

The video section explains why decoding alone is not enough. AVD returns a framebuffer with the input's colour space, bit depth and dimensions, so playback needs scaling and conversion. DCP can do some of this, but direct scanout fails whenever a cursor or window occludes the video, and GPU compositing erases AVD's power savings. The team introduces MSR, which they believe is a media scaler and rotator, as the next piece.
