---
id: 5839d66a54
title: Kyverno admission policies block AI model routing that RBAC cannot see
original_title: Policy as code for multi-tenant AI inference with Kyverno and the Gateway API
url: >-
  https://www.cncf.io/blog/2026/12/28/policy-as-code-for-multi-tenant-ai-inference-with-kyverno-and-the-gateway-api/
source: CNCF
kind: blog
section: infrastructure
date: "2026-12-28"
published_at: "2026-12-28T12:00:00.000Z"
authors:
  - Alessandro Fael Garcia
  - Ciara Stacke
  - F5
comments: null
tags:
  - kyverno
  - kubernetes
  - gateway-api
  - policy-as-code
  - ai-inference
  - blog
why_read: >-
  The full CEL policy definitions for both scenarios, and how RBAC, Kyverno admission and gateway
  validation split the checks.
rank: 4
interest_score: 7
depth_score: 7
novelty_score: 6
utility_score: 8
scored: true
model: glm-5.3
---

A CNCF post by two F5 engineers shows how tenant teams on a shared Kubernetes cluster can route traffic to AI models the platform team never approved. With the Gateway API Inference Extension, an HTTPRoute points at an InferencePool, a group of model server pods with an endpoint picker. RBAC decides who may create that route, but not which model it targets, which GPUs it uses, or who pays.

In the first scenario, a support team points its route at a research team's fine-tuned model, and a developer on the research team creates the ReferenceGrant that permits it. RBAC allows the grant and gateway validation passes it. The Kyverno policy restrict-inferencepool-referencegrants uses a CEL matchCondition to detect grants that share InferencePools, then denies them unless the requester belongs to platform-admins. The rule needs no external lookups, so Kyverno can autogenerate a native ValidatingAdmissionPolicy, and the API server enforces it even if Kyverno is unavailable.

In the second, the support team edits one line of its own HTTPRoute, swapping llama-8b for llama-70b on H100 GPUs. The platform team shares its models through a single ReferenceGrant covering every pool, so nothing checks the approval list. The restrict-model-access policy reads each team's approved models from a ConfigMap only the platform team can edit, and compares them with the route's backends. The scenarios run on NGINX Gateway Fabric, but the policies work with any implementation supporting InferencePools.

The post outlines three scenarios. This excerpt ends partway through the second policy, so the third scenario and its rule are not covered here. The demo cluster gives a research team the premium tier and a support team the standard tier, and a list only the platform team can change names the models each may use.
