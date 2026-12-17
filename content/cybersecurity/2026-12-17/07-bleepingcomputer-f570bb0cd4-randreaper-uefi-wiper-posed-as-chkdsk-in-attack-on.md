---
id: f570bb0cd4
title: RandReaper UEFI wiper posed as CHKDSK in attack on Israeli company
original_title: RandReaper UEFI data wiper poses as Windows CHKDSK while erasing drives
url: >-
  https://www.bleepingcomputer.com/news/security/randreaper-uefi-data-wiper-poses-as-windows-chkdsk-while-erasing-drives/
source: BleepingComputer
kind: news
section: threat-research
date: "2026-12-17"
published_at: "2026-12-16T16:46:07.000Z"
authors:
  - Lawrence Abrams
comments: null
tags:
  - randreaper
  - uefi
  - data-wiper
  - secure-boot
  - chkdsk
  - news
why_read: >-
  ESET's analysis details the wiper's BIOS and UEFI wiping methods, its Secure Boot limitation, and
  the controls that stop it.
rank: 7
interest_score: 7.3
depth_score: 7
novelty_score: 9
utility_score: 6
scored: true
model: glm-5.3
---

ESET has published a technical analysis of RandReaper, a Rust-based data wiper used against an Israeli company in March 2026. The malware pairs a Windows installer, Outlook_Installer.exe, with a UEFI application, uefi_eraser.efi. On BIOS machines it erases the primary disk and overwrites the master boot record. On UEFI machines it replaces bootloaders so the wiper runs before Windows. It overwrites fixed and removable drives with random data from the processor's RDRAND instruction, and does not wipe at all if the processor lacks RDRAND.

The wiper is unsigned, so UEFI Secure Boot blocks it from executing. ESET found no evidence of a Secure Boot bypass and could not determine how the wiper actually ran. The defences follow directly. Enable Secure Boot, install firmware updates, retire unsupported hardware, and monitor the boot chain and EFI System Partition for unexpected changes.

The deployment was buggy but the attackers adapted. A coding error in how the installer handled Windows file handles stopped it finding the EFI System Partition, so the UEFI wiper never installed through it. The attackers instead dropped standalone copies in the root of C: and in Desktop and Documents folders. ESET could not determine how they first entered the network. While wiping, the malware shows a fake CHKDSK screen and changes the wallpaper to a Hebrew message.
