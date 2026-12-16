---
id: 2ee25d97a6
title: Unfixed iOS sandbox escape published after Apple report stalled for five months
original_title: Researcher releases iOS zero-day after no response from Apple
url: https://github.com/lostfnm/hotd0g
source: Hacker News (100+ points)
kind: community
section: security
date: "2026-12-16"
published_at: "2026-12-15T16:03:32.000Z"
authors:
  - edent
comments: https://news.ycombinator.com/item?id=50906571
tags:
  - ios
  - security
  - zero-day
  - sandbox-escape
  - apple
  - disclosure
  - community
why_read: >-
  The write-up walks the full chain, from the missing XPC access check in siriactionsd to the
  PhotosFileProvider traversal, with code for each step.
rank: 4
interest_score: 7
depth_score: 6
novelty_score: 9
utility_score: 6
scored: true
model: glm-5.3
---

A researcher has published hotd0g, a sandbox escape for iOS 15.0 through 27.3 RC that is still a zero-day at the time of writing. It grants read and write access to /private/var/mobile/Containers, /private/var/mobile/Media and /private/var/mobile/Library, plus anything mobile-owned beneath them, excluding Keychain, TCC and live Health data. The researcher reported the bug to Apple on 24/07/2026. They say the report never moved, and that a Fall 2026 fix estimate later disappeared.

For anyone shipping or securing iOS apps, this breaks the containment the sandbox promises. A caller can read and write the data containers of other apps, plus media and library files, on any device running the affected versions. The root cause is a familiar failure mode for anyone exposing a privileged interface. One method among roughly 70 on the XPC service is missing the access check its siblings enforce.

The chain starts in siriactionsd, which vends com.apple.siri.VoiceShortcuts.xpc. Its resolveBookmarkData method resolves caller-supplied bookmarks without the VCAccessSpecifier allowFileBookmarksAccess check that the near-identical resolveFilePath method enforces. The HMAC integrity blob is resolved on a path that never validates it, so a real blob can be kept while the provider and item are swapped. Pointing the provider at PhotosFileProvider, which has its own path traversal, and setting the item to ../../../../Data/Application yields access to other apps' containers. A LocalStorage forge using fid=<inode> resolves inodes via fsgetpath and reaches /private/var/mobile/Library.

The researcher has not shared the exploit, yet says at least two other people have it in hand. They expect no payout if anyone releases publicly before a patch, and no recognition unless they release first. They cite that incentive as the reason for publishing now. They could not determine whether the impact extends beyond the listed roots.
