---
id: e6a5ee203e
title: Cloudflare incident response calls up 3,000% as attackers adopt agentic frameworks
original_title: "Lessons from the front lines: Defending against AI-powered cyber attacks"
url: https://blog.cloudflare.com/defending-against-ai-powered-cyber-attacks/
source: Cloudflare Blog
kind: blog
section: security
date: "2026-12-23"
published_at: "2026-12-22T17:10:18.000Z"
authors:
  - Blake Darché
comments: null
tags:
  - security
  - ai-agents
  - incident-response
  - threat-intelligence
  - staging-environments
  - blog
why_read: >-
  You get the full phase-by-phase request logs of an agentic AI compromise, plus Cloudflare's
  guidance on locking down non-production environments.
rank: 9
interest_score: 6.3
depth_score: 6
novelty_score: 7
utility_score: 6
scored: true
model: glm-5.3
---

Cloudflare's REACT incident response unit has seen a 3,000% increase in calls since December 1. The company attributes the surge to threat actors using agentic offensive frameworks, including nation-states compromising government targets. Its Cloudforce One teams tracked the activity across several environments, sectors, and geographies. Attacks now concentrate on staging, development, test, and QA sites that lack edge defenses but often hold production code, credentials, or cloned data. Web attacks are also shifting from SQL injection towards business logic flaws.

For anyone running staging sites or preview deployments, this is the threat model. In Cloudflare's anonymized walkthrough the perimeter held for 3.5 hours, then the attacker enumerated pull-request previews numbered pr-1, pr-2 and so on, downloading 4,200 compressed test reports of about 200 MB. The same backend was also reachable at an unprotected default platform address, yielding 141 user sessions with no authentication.

Cloudflare's central claim is that error messages have become attack instructions. A request blocked as Python-urllib returned five seconds later claiming to be Chrome and was served by the origin. A redirected docs request came back one second later through a serverless relay to mask its origin, and the edge blocked it. Over 22 minutes and 35 rotating Tor exit IPs, an agent walked a password-update endpoint from 415 to 400 to 500, refining the payload each time.

The aftermath matters as much as the entry. The attacker returned with a valid API token under five hours after the session scrape. Rate limits produced roughly 10,000 429 responses, but the token was never revoked, and the attacker spent ten hours inside the account validating usernames, passwords, and tokens. The last request was a 404. They left when finished, not because anyone ejected them. Cloudflare separately notes that billions of compromised credentials in circulation make account takeover easier.
