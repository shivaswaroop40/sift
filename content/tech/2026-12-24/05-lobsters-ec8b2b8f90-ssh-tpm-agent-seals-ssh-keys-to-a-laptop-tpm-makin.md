---
id: ec8b2b8f90
title: ssh-tpm-agent seals SSH keys to a laptop TPM, making leaked key files useless
original_title: Lock SSH keys to your laptop by using its Trusted Platform Module
url: https://mkir.ch/2026-12-23/ssh-keys-with-tpm.html
source: Lobsters
kind: community
section: security
date: "2026-12-24"
published_at: "2026-12-24T08:18:22.000Z"
authors:
  - mkir.ch via Guinness
  - mkir.ch via Guinness
comments: https://lobste.rs/s/wtxxgm/lock_ssh_keys_your_laptop_by_using_its
tags:
  - ssh
  - tpm
  - security
  - systemd
  - linux
  - community
why_read: >-
  The original gives the exact commands, config lines and systemd unit edits needed to move your SSH
  keys into a TPM.
rank: 5
interest_score: 7
depth_score: 7
novelty_score: 6
utility_score: 8
scored: true
model: glm-5.3
---

A blog post describes moving SSH keys into a laptop's Trusted Platform Module using Foxboron's ssh-tpm-agent. Keys are created and verified by the TPM, so each pair is cryptographically bound to the machine that produced it. A leaked ~/.ssh directory becomes useless without that hardware. The author generates keys with ssh-tpm-keygen -t 384, forcing the P-384 curve, and runs the agent as a systemd socket-activated user service.

Many engineers keep long, passphrase-free keys in ~/.ssh. TPM sealing gives hardware-token protection without buying a Yubikey or carrying one on a keychain. The ssh-tpm-agent author demonstrates the point by displaying his password-less private key in public talks. The cost is a more involved setup and occasional agent restarts after key or configuration changes.

Two caveats remain. P-384 is not post-quantum, so the author expects another key migration before 2030, though the curve is believed to withstand the NSA in the meantime. A stolen laptop is still a problem if its storage is decrypted, which is why the author also sets a passphrase. Dependencies are tpm2-tools for tss-group access to /dev/tpmrm0 and openssh-askpass for the one-time prompt.
