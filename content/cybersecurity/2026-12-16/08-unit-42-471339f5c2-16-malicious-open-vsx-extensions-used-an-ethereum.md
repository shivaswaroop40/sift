---
id: 471339f5c2
title: 16 malicious Open VSX extensions used an Ethereum smart contract as C2
original_title: "Blockchain-Powered Malware: How 16 Open VSX Extensions Turned Ethereum into C2"
url: https://unit42.paloaltonetworks.com/open-vsx-solidity-malware-ethereum/
source: Unit 42
kind: research
section: threat-research
date: "2026-12-16"
published_at: "2026-12-15T15:00:08.000Z"
authors:
  - Lotan Sery
comments: null
tags:
  - supply-chain
  - malware
  - c2
  - ethereum
  - open-vsx
  - persistence
  - research
why_read: >-
  The full write-up gives the stage-by-stage attack flow, the smart contract C2 mechanics, and the
  indicators of compromise for the 16 extensions.
rank: 8
interest_score: 7
depth_score: 7
novelty_score: 8
utility_score: 6
scored: true
model: glm-5.3
---

Unit 42 identified 16 malicious Open VSX extensions that typosquatted popular Solidity tools. The extensions worked as real linters while establishing persistence on macOS, Linux and Windows. The Windows variant fetched its next-stage payload URL from an immutable Ethereum smart contract instead of a hardcoded domain, then downloaded a Trojan hidden in a JPEG and loaded it into memory without touching disk. The extensions gathered over 200,000 installs before removal, which Unit 42 assesses as artificial inflation.

Blockchain C2 complicates the usual defences. The contract runs on a decentralised network, so it cannot be taken down through a hosting provider or registrar. The malware reaches it through legitimate Ethereum RPC endpoints, which makes perimeter blocking hard. If a payload server is blocked, the attackers send a new transaction from a controlled wallet to update the stored address, and every infected machine retrieves the new destination on its next check-in.

The extension code resolves child_process and exec via SHA-256 to evade scanning. A bundled autoUpdate.js sets persistence through a LaunchAgent on macOS, systemd on Linux, or a Registry Run key on Windows. The downloaded app.js hides a PowerShell script inside 2.4 MB of junk data. That script fetches MSI_121350.png, which carries the Trojan Fiber.Program.dll, and executes it in memory by invoking Fiber.Program.Main().

The extensions had already been removed from Open VSX by the time the investigation began in April 2026. Unit 42 advises checking environments against its indicators of compromise and removing any installations found. Since the install figures were inflated with bots and scripted downloads, a high count is not evidence that an extension is safe.
