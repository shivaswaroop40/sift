---
id: c21b5848a1
title: Apple TLS bug enables full 0-click AirDrop attack chain on iOS 27.3
original_title: A full 0-click AirDrop chain from a TLS bug
url: https://calif.io/research/airdrop
source: Hacker News (100+ points)
kind: community
section: security
date: "2026-12-25"
published_at: "2026-12-24T21:42:31.000Z"
authors:
  - tech234a
comments: https://news.ycombinator.com/item?id=51043148
tags:
  - airdrop
  - tls
  - ios
  - boringssl
  - zero-click
  - x509
  - community
why_read: >-
  You get the certificate parsing analysis, the exact patched function in libboringssl, and
  indicators of compromise for unified logs and sysdiagnose.
rank: 2
interest_score: 7.3
depth_score: 8
novelty_score: 8
utility_score: 6
scored: true
model: glm-5.3
---

Researchers at Calif have turned CVE-2026-114015, a TLS bug Apple fixed days ago, into a full 0-click chain against iOS 27.3. In the demo, a laptop with none of the owner's keys sends a crafted PDF to an iPhone 18 Pro set to Contacts Only, and nobody touches the phone. The TLS bug lets the laptop pass as the owner, so AirDrop opens the PDF. The PDF exploits the viewer, a second stage escapes the sandbox, and a kernel exploit takes over the phone.

Most people read the bug as a way to intercept plaintext traffic. Calif looked for other attack paths and found that it lets an attacker appear under someone else's name, defeating the Contacts Only setting. The first two links also stand on their own. Any exploit that needs its victim to open a document gets that step for free, converting a 1-click attack into a 0-click one.

The root cause is a mismatch between two parsers. Apple runs BoringSSL in buffers mode, which does no X.509 validation, but it still extracts the peer's public key from the first certificate to verify the handshake signature, and it never checks the certificate's own signature. Apple's SecCertificateParse reads the whole certificate and rejects serial numbers longer than 37 bytes. The old glue code dropped such a malformed leaf and promoted the next certificate, so the handshake key and the identity came from different certificates.

Apple's fix, in libboringssl 583.62.2, makes a parse failure fatal at position 0 in boringssl_helper_copy_certificates_from_CRYPTO_BUFFERs. The researchers found it by diffing iPhone 18 Pro firmware 27.3 against 27.3.1 with ipsw. The blog withholds the PDF, sandbox and kernel exploits and promises technical details later, but it publishes indicators of compromise for unified logs and sysdiagnose.
