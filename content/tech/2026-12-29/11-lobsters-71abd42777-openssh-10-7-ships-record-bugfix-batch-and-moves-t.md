---
id: 71abd42777
title: OpenSSH 10.7 ships record bugfix batch and moves to faster releases
original_title: "OpenSSH: 10.7"
url: https://www.openssh.org/releasenotes.html
source: Lobsters
kind: community
section: security
date: "2026-12-29"
published_at: "2026-12-28T15:28:12.000Z"
authors:
  - openssh.org via telemachus
  - openssh.org via telemachus
comments: https://lobste.rs/s/igzc2t/openssh_10_7
tags:
  - openssh
  - ssh
  - security
  - post-quantum
  - deprecation
  - community
why_read: >-
  The release notes give the full fix list, the deprecation schedule for compression and classical
  key exchange, and every incompatible change.
rank: 11
interest_score: 6.7
depth_score: 5
novelty_score: 8
utility_score: 7
scored: true
model: glm-5.3
---

OpenSSH 10.7 was released on 2026-12-28, with the portable build mislabelled 10.7p2 through an oversight; the tarballs are identical and the git tags point to the same commit. The release carries what the team calls an unprecedented number of bug fixes, some with security impact. More changes were committed in the 2.5 months since 10.6 than in the whole of 2025, driven by community reports and Anthropic's OSS scanner.

The release cadence is changing too. Many AI-filed reports turn out to have no impact under a realistic threat model, but several bugs first identified by AI tools were later found independently by other researchers. That suggests adversaries can find them as well. OpenSSH will now ship fixes more frequently rather than batching them for the next planned release, so operators should expect shorter intervals between versions.

The cryptographic direction is explicit. This release is the project's initial response to uncertainty about classical cryptography, prioritising a move to post-quantum algorithms. Compression support will be removed, starting with the server disabling it by default, because vulnerabilities in its SSH protocol integration appear unfixable; applications using SSH as a transport should implement their own compression. The next release disables finite field Diffie-Hellman in the client by default and elliptic curve Diffie-Hellman over prime fields below 384 bits in the server.

Some changes break existing setups. The %C and %j token calculation has changed, so ControlPath multiplexing sockets created by older releases will not match. A KnownHostsCommand that fails to parse or execute is now fatal. On Linux, sftp-server refuses to open files or directories on procfs by default; a new -O allow-procfs option restores access. Apart from the first three issues in the security section, the fixed security bugs have limited impact or need rare configurations.
