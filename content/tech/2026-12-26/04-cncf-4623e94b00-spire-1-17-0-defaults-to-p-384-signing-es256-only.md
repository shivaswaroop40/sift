---
id: 4623e94b00
title: SPIRE 1.17.0 defaults to P-384 signing; ES256-only verifiers fail on first token
original_title: When can you retire a signing algorithm?
url: https://www.cncf.io/blog/2026/12/25/when-can-you-retire-a-signing-algorithm/
source: CNCF
kind: blog
section: security
date: "2026-12-26"
published_at: "2026-12-25T12:30:00.000Z"
authors:
  - Andrés Vega
  - Ryan Hurst
  - Messier 42 (M42)
comments: null
tags:
  - spire
  - spiffe
  - post-quantum
  - cryptography
  - workload-identity
  - blog
why_read: >-
  A concrete test plan for issuing ML-DSA credentials in SPIRE, plus the US and UK deadlines that
  set your migration window.
rank: 4
interest_score: 6.3
depth_score: 7
novelty_score: 6
utility_score: 6
scored: true
model: glm-5.3
---

SPIRE 1.17.0, released on December 21, changed the default elliptic curve for signing workload credentials from P-256 to P-384. The first token after an upgrade may still carry an ES256 signature. After key rotation, the same request returns ES384. Explicitly configured P-256 keeps working. A service that accepts only ES256 may appear to work after the upgrade, then fail on the first ES384 token it receives.

The hard part is coordination, not the curve. Retiring a signing algorithm means knowing that every receiving service can verify the new signatures, and each service may be on its own release schedule. The authors measure cryptoagility by how many of those releases you must coordinate. SPIFFE IDs survive key changes, so access rules stay put, but verifiers still need to accept the new algorithm and pick up the new public keys.

The deadlines do not move when you switch curves. Under Executive Order 14412, US civilian agencies have until December 31, 2030 for post-quantum key establishment and December 31, 2031 for signatures. NIST IR 8547, finalized in October 2026, deprecates ECDSA after 2030 and disallows it after 2035. The UK's NCSC wants highest-priority work done by January 1, 2031. Suppliers must work backwards from these dates, since a customer needing a year to test means shipping by December 2029.

SPIRE 1.16.1 already supports ML-DSA for both X.509-SVIDs and JWT-SVIDs. A CA can sign a certificate with ML-DSA while the application still authenticates with an ECDSA key in the TLS handshake, so both signatures need checking. During rotation, SPIRE publishes the new public key before issuing tokens signed with the new private key, so verifiers can be checked in advance. One adopter issuing 40 million workload certificates a day moved mutual TLS into Envoy, so TLS fixes ship with proxy updates rather than application rebuilds.
