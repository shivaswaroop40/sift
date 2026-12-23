---
id: a38df3fc50
title: DNSSEC gap lets signed child zones forge parent answers with the AD bit set
original_title: "A Valid Signature in the Wrong Zone: DNSSEC Insights From ACM CCS 2026, DNS-OARC 47 and IETF 127"
url: https://unit42.paloaltonetworks.com/dnssec-insights-acm-ccs-2026/
source: Unit 42
kind: research
section: vulnerabilities
date: "2026-12-23"
published_at: "2026-12-22T23:00:48.000Z"
authors:
  - Daiping Liu
  - Qifan Zhang
comments: null
tags:
  - dnssec
  - cache-poisoning
  - wildcard
  - resolver
  - nsec
  - research
why_read: >-
  Get the three-query attack path, resolver test matrix and proposed RFC changes for wildcard
  validation and cached synthesis.
rank: 2
interest_score: 8
depth_score: 8
novelty_score: 8
utility_score: 8
scored: true
model: kimi-k3
---

Unit 42 and academic partners modelled 10 DNSSEC RFCs together and checked 23 security properties with Tamarin and ProVerif. Seventeen held; of the six failures, three reproduced known attacks and three were new. The main flaw is cross-zone wildcard cache poisoning. The registrant of a signed child zone can make a vulnerable validating resolver return forged answers for nonexistent names in its parent zone, with the authenticated data bit set.

The attack needs no on-path position, key compromise or misconfiguration. Three queries cache a child-signed record as the parent wildcard, cache a genuine parent NSEC proof, then trigger synthesis. All four affected resolvers enable aggressive synthesis by default. Fixes are BIND 9.20.26 or 9.21.24, Knot Resolver 6.4.1, PowerDNS Recursor 5.2.12, 5.3.9 or 5.4.4, and Unbound 1.25.2. BIND is CVE-2026-11721, PowerDNS CVE-2026-52688 and Unbound CVE-2026-44690; Knot’s fix has no CVE. Unbound’s variant yielded an AD=0 forgery. Technitium and Hickory DNS were unaffected because they do not synthesise from cached wildcards.

Exposure is not the same as the scan counts. On 1 May 2026, 3,742 of 62,618 validating open resolvers (6.0%) synthesised answers from cached NSEC records, but the scan did not test exploitation. A September scan found 51 of 1,438 TLDs returned the required parent NSEC record. NSEC3, outside the analysed attack path, was used by 1,309 TLDs, limiting exposure at the top level.

The other new flaws make resolvers return NXDOMAIN for existing names by reusing cached denial records outside the conditions that made them trustworthy. One involves unvalidated records injected during a negative trust anchor; the other uses inconsistent NSEC and NSEC3 proofs. Maintainers described these as design trade-offs or pointed to documentation warnings. Unit 42’s Internet-Draft would make validators reject rebuilt wildcard names outside the signer’s zone and restrict synthesis to data bound by validation to its original owner and signing zone.
