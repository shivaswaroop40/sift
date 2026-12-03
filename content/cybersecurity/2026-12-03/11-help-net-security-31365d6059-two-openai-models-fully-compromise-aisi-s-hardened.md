---
id: 31365d6059
title: Two OpenAI models fully compromise AISI's hardened Zero Energy cyber range
original_title: AI models crack AISI’s hardened cyber range, NCSC urges orgs to revisit risk assessments
url: https://www.helpnetsecurity.com/2026/12/02/ai-models-crack-aisis-hardened-cyber-range/
source: Help Net Security
kind: news
section: threat-research
date: "2026-12-03"
published_at: "2026-12-02T12:31:17.000Z"
authors:
  - Zeljka Zorz
comments: null
tags:
  - ai-security
  - aisi
  - ncsc
  - active-directory
  - risk-assessment
  - llm-agents
  - news
why_read: >-
  The original gives AISI's full list of test caveats and the NCSC's defensive priorities, which
  help you judge how far this result applies to your own estate.
rank: 11
interest_score: 6.7
depth_score: 6
novelty_score: 8
utility_score: 6
scored: true
model: claude-sonnet-5-5
---

The UK AI Security Institute reported that GPT-6.2 Astra and GPT-6 Astra solved its Zero Energy range in every completed run. The older GPT-5.6 Sol failed every time. The range has three Active Directory forests and uses single sign-on, a privileged admin workstation, signed or encrypted traffic and endpoint protection. The goal was to recover the NT hash of the research domain's Administrator account, with no planted attack path.

The median GPT-6.2 Astra run took 15.4 hours, used 73.1 million tokens and cost $168. GPT-6 Astra took 42.6 hours and $429 per solve. AISI says the models formed hypotheses, ran experiments and built or repaired their own tools. It says none of its earlier ranges produced this behaviour.

The caveats are substantial. Model safeguards were off, and there was no SOC or incident response. Credential Guard and VBS were disabled, and the patch baseline predated September 2026. The network was small, on-premises only and had no real users. A router misconfiguration also gave the models a better starting position than intended.

The UK NCSC's Peter Haigh said the result does not prove AI can reliably breach a hardened organisation, but that some UK enterprise networks could plausibly fall. He expects open-weight models to match this capability during 2027 and advises treating risk assessments from 2025 or earlier as out of date. His advice centres on reducing exposure, patching within hours, monitoring, strong authentication and rehearsed recovery.
