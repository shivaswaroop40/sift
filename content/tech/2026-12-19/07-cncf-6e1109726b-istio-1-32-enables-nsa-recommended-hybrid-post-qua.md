---
id: 6e1109726b
title: Istio 1.32+ enables NSA-recommended hybrid post-quantum key exchange by default
original_title: Istio PQC Update
url: https://www.cncf.io/blog/2026/12/18/istio-pqc-update/
source: CNCF
kind: blog
section: security
date: "2026-12-19"
published_at: "2026-12-18T12:30:00.000Z"
authors:
  - Jackie Maertens
  - Mitch Connors
  - and Francisco Herrera on behalf of the Istio PSWG
  - Steering Committee
  - and Technical Oversight Committee
comments: null
tags:
  - istio
  - post-quantum-cryptography
  - tls
  - mtls
  - security
  - kubernetes
  - blog
why_read: >-
  The original gives the exact meshConfig settings, deadlines and component-by-component breakdown
  for migrating an Istio mesh to post-quantum cryptography.
rank: 7
interest_score: 6.7
depth_score: 6
novelty_score: 7
utility_score: 7
scored: true
model: glm-5.3
---

Istio's security and steering groups have responded to an NSA advisory recommending immediate adoption of post-quantum cryptography. Istio 1.32 and later supports the recommended X25519MLKEM768 hybrid key exchange by default on all TLS connections. Versions 1.26 and later can add it to ingress and egress gateways through meshConfig.tlsDefaults.ecdhCurves. The advisory treats P-256, X25519 and Ed25519 as weakened, with RSA 3072 and P-384 as interim measures.

The concern is harvest now, decrypt later. Traffic recorded today under quantum-vulnerable key exchange could be decrypted in future, exposing requests, responses and credentials. Broken signing keys would let an attacker impersonate workloads, gateways or control-plane endpoints, and a compromised CA key would enable certificate forgery. The post stresses this is not evidence that Istio's current cryptography has been exploited.

The hard part is mesh mTLS. Sidecars, waypoints and ztunnel have no curve setting, so the only way to drop classical curves there is the experimental COMPLIANCE_POLICY=pqc setting. It enforces TLS 1.3 with X25519MLKEM768 only and no fallback, so peers without support fail to connect. On istiod it overrides the ecdhCurves setting for every proxy it configures. Removing P-256 and X25519 from gateways may also break older clients.

The project sets deadlines of January 2027 to remove P-256 and X25519 key exchange and March 2027 to migrate signatures and certificates. Gaps remain. ML-DSA is not yet supported for Istio certificates, ztunnel uses P-256 until a P-384 option ships, and the fips-140 compliance policies restrict Istiod to classical curves. Default sidecar workload certificates are RSA 2048.
