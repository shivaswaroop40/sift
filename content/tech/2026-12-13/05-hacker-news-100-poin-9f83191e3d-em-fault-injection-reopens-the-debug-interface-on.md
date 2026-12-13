---
id: 9f83191e3d
title: EM fault injection reopens the debug interface on a Bosch smart home shutter controller
original_title: Extracting Smart Home Device Firmware with Electromagnetic Fault Injection
url: https://github.com/vegantransistor/BoschSmartHome/blob/main/P2/README.md
source: Hacker News (100+ points)
kind: community
section: security
date: "2026-12-13"
published_at: "2026-12-13T04:34:55.000Z"
authors:
  - flotwig
comments: https://news.ycombinator.com/item?id=50872883
tags:
  - fault-injection
  - hardware-security
  - firmware-extraction
  - efm32
  - side-channel
  - smart-home
  - community
why_read: >-
  A step-by-step account of the EM-FI setup, the side-channel timing method and the brute-force
  search that reopened the EFM32 debug interface.
rank: 5
interest_score: 6.7
depth_score: 8
novelty_score: 7
utility_score: 5
scored: true
model: glm-5.3
---

A researcher has pulled the firmware from a Bosch Smart Home shutter controller, the Rolladensteuerung I, by attacking its EFM32 microcontroller with electromagnetic fault injection. The EFM32 debug lock can always be cleared, but the chip erases flash and SRAM first, which blocks direct extraction. A magnetic pulse timed to the boot sequence instead flips internal CMOS state while the chip reads its flash lock bits. The Serial Wire Debug interface reopens with flash intact, and Segger J-Flash reads out the full image.

The result matters for embedded device makers. Flash-based debug locks do not survive an attacker with physical access. Once the interface is open, the whole flash image can be copied and the lock bits rewritten, leaving debug access permanently enabled while the device still works normally. Any secret baked into firmware should be treated as recoverable in that threat model.

The setup was standard EMC test gear, not custom hardware. A second-hand Langer BS 06DB-s pulse generator, rewired for low-jitter external triggering, drove a Langer EMV probe. A Rigol signal generator provided the programmable delay. Timing came from a simple power side-channel, comparing locked and unlocked boot traces at a decoupling capacitor. The RC oscillator drifts with temperature, so the delay needs tuning. Position and pulse amplitude were brute-forced. The fault is transient and does not survive reset. LimitedResults disclosed the weakness in 2021.
