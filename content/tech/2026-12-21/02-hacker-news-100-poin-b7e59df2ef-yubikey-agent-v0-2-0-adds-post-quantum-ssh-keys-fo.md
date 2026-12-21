---
id: b7e59df2ef
title: yubikey-agent v0.2.0 adds post-quantum SSH keys for YubiKey 4/5 and 6
original_title: Yubikey-Agent, Now with Post-Quantum SSH Keys
url: https://words.filippo.io/yubikey-agent-pqc/
source: Hacker News (100+ points)
kind: community
section: security
date: "2026-12-21"
published_at: "2026-12-21T01:59:29.000Z"
authors:
  - todsacerdoti
comments: https://news.ycombinator.com/item?id=50984249
tags:
  - ssh
  - yubikey
  - post-quantum
  - piv
  - openssh
  - hardware-keys
  - community
why_read: >-
  You get the full key matrix per YubiKey model, the PIV hybrid-key spec, and the fake-YubiKey
  testing harness behind the release.
rank: 2
interest_score: 7
depth_score: 7
novelty_score: 7
utility_score: 7
scored: true
model: glm-5.3
---

yubikey-agent v0.2.0 adds post-quantum SSH keys on current YubiKey 4/5 and the upcoming YubiKey 6. No single key type fits every server, so setup generates a small set and walks through picking the most secure one per server. A YubiKey 5.7 gets ssh-mldsa87-p384 with the P-384 half in hardware, ssh-mldsa44-ed25519 with the Ed25519 half in hardware, and ecdsa-sha2-nistp384. A YubiKey 6 puts the ML-DSA-44 half in hardware instead. The agent offers all keys to ssh, so login works whichever one a server takes.

The gap drives the design. The only post-quantum type in a shipped OpenSSH release is ssh-mldsa44-ed25519, added in OpenSSH 10.6 in October 2026, and only YubiKey 5.7 and later do Ed25519 in the PIV applet. ssh-mldsa87-p384 exists only on OpenSSH master, so slow-moving distributions do not have it. Older YubiKeys are left with non-post-quantum ecdsa-sha2-nistp384. Authentication is as weak as its weakest option, so the post warns against putting every key in one server's authorized_keys.

PIV applets hold one key and certificate pair per slot, a poor fit for hybrids. The drafted spec, slated for C2SP, stores an encryption key in a PIN-protected object such as Fingerprints or Facial Image, seals per-slot data with it, keeps the software half's private key in a sealed object, and puts its public key in an X.509 certificate extension. OpenSSH has no pure ML-DSA key type, so hybrids are unavoidable. The weaker half goes in hardware, so an attacker must both compromise the computer and crack the weak algorithm.

Testing is new. A fake YubiKey implements the low-level APDU layer and emulates firmware versions down to their bugs, and an opt-in mode runs each test on real hardware and the fake side by side, checking the responses match. The author says this would have been unrealistic before coding agents and took half a day. v0.2.0 also handles multiple YubiKeys at once, shares the connection so ykman works while the agent runs, and works around a pre-5.4.3 bug where adding a large object crashes the key and loses data.
