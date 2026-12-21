---
id: 9355a882ec
title: GitHub Apps now accept Actions OIDC tokens as federated credentials
original_title: GitHub Apps now trust Actions workflows as credentials
url: >-
  https://blog.github.com/changelog/2026-12-18-github-apps-now-trust-actions-workflows-as-credentials/
source: Lobsters
kind: community
section: security
date: "2026-12-21"
published_at: "2026-12-21T12:23:37.000Z"
authors:
  - blog.github.com via natfu
  - blog.github.com via natfu
comments: https://lobste.rs/s/ov89nc/github_apps_now_trust_actions_workflows
tags:
  - github-actions
  - oidc
  - github-apps
  - secrets
  - authentication
  - community
why_read: >-
  The changelog post gives the exact policy fields, the action version, and the migration steps for
  replacing an app private key with federated credentials.
rank: 7
interest_score: 6
depth_score: 5
novelty_score: 7
utility_score: 6
scored: true
model: glm-5.3
---

GitHub Apps now support workload federation for Actions workflows, in public preview. A trusted workflow exchanges its OpenID Connect token at runtime for a short-lived installation access token, so the app's private key no longer needs to sit in Actions secrets. Setup requires an organisation owner or app manager to define a federation policy naming the repository, workflow file, branch, and event types.

This removes a long-lived credential from CI. Workflows that use a GitHub App to reach organisation resources or other repositories previously had to store and rotate the private key. The federated token is short-lived, and its access is limited to the permissions and repositories granted to the app installation, so there is no standing secret to leak or rotate.

The preview is narrow. Each app supports up to 10 policies, and each policy trusts one workflow file in one repository on one branch, so more workflows mean more policies. Only private GitHub Apps installable on their owning organisation are supported, and workflows must run in that same organisation. Workflows need actions/create-github-app-token v3.5.0 or later, with the private-key input omitted and id-token: write granted. GitHub Actions is the only trusted issuer so far.
