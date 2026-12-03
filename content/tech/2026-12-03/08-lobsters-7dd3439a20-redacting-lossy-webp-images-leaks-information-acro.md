---
id: 7dd3439a20
title: Redacting lossy WebP images leaks information across the whole picture, unlike JPEG
original_title: Take care redacting WebP images
url: https://octet-stream.net/b/scb/2026-11-29-take-care-redacting-webp-images.html
source: Lobsters
kind: community
section: security
date: "2026-12-03"
published_at: "2026-12-02T07:16:08.000Z"
authors:
  - octet-stream.net by thombles
  - octet-stream.net by thombles
comments: https://lobste.rs/s/pyhph5/take_care_redacting_webp_images
tags:
  - webp
  - jpeg
  - redaction
  - image-compression
  - privacy
  - security
  - community
why_read: >-
  You get the two diff images that show the difference between JPEG and WebP containment, which the
  summary can only describe.
rank: 8
interest_score: 6.7
depth_score: 6
novelty_score: 7
utility_score: 7
scored: true
model: claude-sonnet-5-5
---

Thomas Karpiniec tested redaction on lossy images. He saved a JPEG at quality 50 showing the word YES, painted a black box 2px past the glyphs, and saved the result as PNG. He repeated this with NO. Amplifying the pixel difference 20x showed a deterministic ring of artefacts outside the box.

With JPEG the effect stays within 8x8 pixel blocks, so an 8px buffer around the redaction is enough. Lossy WebP (VP8) behaved differently. The diff between the YES and NO versions showed an effect across the entire image, with no obvious margin that would contain it.
