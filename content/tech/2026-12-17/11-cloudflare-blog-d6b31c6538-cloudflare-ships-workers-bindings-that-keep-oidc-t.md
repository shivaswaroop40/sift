---
id: d6b31c6538
title: Cloudflare ships Workers bindings that keep OIDC tokens out of Worker memory
original_title: "You can't leak an OIDC token your Worker never sees: OIDC bindings for Workers"
url: https://blog.cloudflare.com/oidc-workers-bindings/
source: Cloudflare Blog
kind: blog
section: security
date: "2026-12-17"
published_at: "2026-12-16T14:00:00.000Z"
authors:
  - Eric Falcão
comments: null
tags:
  - cloudflare
  - workers
  - oidc
  - workload-identity
  - secrets
  - aws
  - blog
why_read: >-
  It shows the binding config, the AWS IAM trust policy pinning a role to a Worker ID, and a table
  comparing leak paths across static keys, proxies and OIDC.
rank: 11
interest_score: 6.7
depth_score: 7
novelty_score: 7
utility_score: 6
scored: true
model: glm-5.3
---

Cloudflare has put two bindings into open beta in the Workers runtime. federated_credentials gives a Worker a scoped fetch() that handles auth for AWS, Google Cloud, Anthropic and OpenAI, signing AWS requests with SigV4 automatically. oidc_tokens returns a raw signed OIDC JWT via getToken() for custom providers. The runtime holds the credentials and the Worker code never sees them. Existing SDKs work by routing their fetch through the binding, with a placeholder key the runtime strips before forwarding.

Standard OIDC workload identity still leaves two secrets in userland memory, the signed JWT from the identity provider and the temporary credential from the external service. Cloudflare names three leak paths, including debug logs that capture Authorization headers and SSRF redirects that forward a live credential to an attacker-controlled host. A compromised npm package or prompt injection can read tokens from memory. Egress proxies keep keys out of the sandbox but hold long-lived static keys themselves. The binding removes both exposure points, with no sidecar or CA to manage.

Setup for AWS shows the trust model. Each Worker gets a permanent ID on first deploy. The ID survives renames but changes if the Worker is deleted and recreated, so a new Worker with the same name cannot hijack an existing role. The setup registers Cloudflare's /federated issuer as an IAM OIDC identity provider in AWS and pins the role trust policy to that Worker's subject. Four providers are supported today, with more promised, and the feature is in open beta.
