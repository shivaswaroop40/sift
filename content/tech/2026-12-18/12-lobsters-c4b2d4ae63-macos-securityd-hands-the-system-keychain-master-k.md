---
id: c4b2d4ae63
title: macOS securityd hands the System keychain master key to any local process
original_title: macOS securityd hands the System keychain master key to any process
url: https://seriot.ch/security/macos_securityd_system.html
source: Lobsters
kind: community
section: security
date: "2026-12-18"
published_at: "2026-12-17T22:02:08.000Z"
authors:
  - seriot.ch via videah
  - seriot.ch via videah
comments: https://lobste.rs/s/qfliod/macos_securityd_hands_system_keychain
tags:
  - macos
  - keychain
  - securityd
  - cssm
  - vulnerability
  - community
why_read: >-
  You get the root-cause analysis of securityd's keychain code, two working proof-of-concept
  programs, and the disclosure timeline.
rank: 12
interest_score: 6.7
depth_score: 6
novelty_score: 8
utility_score: 6
scored: true
model: glm-5.3
---

Nicolas Seriot reports that any local process can extract the master key for macOS's System keychain from securityd. The route is the legacy CSSM keychain API, calling CSSM_DeriveKey with cred set to NULL. The call succeeds without a prompt, including for non-admin and sandboxed callers. Affected versions run from macOS 15.7.4 to the macOS 27.3 beta 2. Seriot reported the issue on 2026-08-06. Apple fixed it in macOS 27.3 and credited him in the security release notes on 2026-12-14.

The key enables offline decryption of every item in the System keychain. Seriot's proof of concept pipes the extracted key into a second tool that prints wifi passwords in clear without calling securityd at all. The same key opens every password item and private key, so an attacker running code as any local user can recover wifi and VPN passwords, Active Directory binding credentials, MDM enrolment tokens, a device-management private key, Bluetooth pairing secrets, and stored RSA and EC certificate keys.

The root cause sits in kcdatabase.cpp. KeychainDatabase::extractMasterKey() takes a cred argument but never uses it, and passing no owner sets an AnyAclSubject ACL, so the caller can wrap the master key out in clear. The MIG routine ucsp_server_extractMasterKey forwards the caller's credentials without authorising anything itself. Opening is automatic. belongsToSystem() is a strncmp of the client-supplied path against /Library/Keychains/, after which securityd opens the database from /var/db/SystemKey with no prompt.
