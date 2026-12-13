---
id: 9c831aad71
title: Threshold tuning cut lateral movement alerts from 187,000 to under 100 in eight days
original_title: How we use ML tools to detect lateral movement
url: https://securelist.com/ml-algorithm-for-detecting-lateral-movement/122219/
source: Securelist
kind: research
section: defence
date: "2026-12-13"
published_at: "2026-12-11T10:00:07.000Z"
authors:
  - Dmitry Anikin
  - Denis Kulik
comments: https://securelist.com/ml-algorithm-for-detecting-lateral-movement/122219/#respond
tags:
  - lateral-movement
  - anomaly-detection
  - isolation-forest
  - windows-logons
  - threshold-tuning
  - research
why_read: >-
  The original walks through the full build, from event selection and aggregation to the filters,
  thresholds and Isolation Forest design behind the detector.
rank: 7
interest_score: 6.3
depth_score: 7
novelty_score: 6
utility_score: 6
scored: true
model: glm-5.3
---

Securelist's SOC and data science teams built an anomaly-based detector for lateral movement, the MITRE ATT&CK tactic TA0008 in which attackers holding a valid compromised account move between hosts using legitimate tools such as RDP, SMB, WinRM and WMI. The system watches Windows events 4624 and 4625, keeps only network logons with LogonType 3 or 10, and flags logons from IP addresses or to hosts an account has never used before. Telemetry covers about 60 million successful logons per day from more than 2 million accounts.

The alert reduction is the practical part. A naive rule treating any unseen parameter as suspicious produced about 187,000 anomalies in eight days. Excluding domain controllers cut false positives by a third, to 121,000. Dropping accounts with short histories left 104,000. The largest gain came from threshold tuning. Flagging only accounts with three or more new IP addresses or hosts per day yielded fewer than a hundred anomalies over the same eight days, a volume analysts can handle.

Even at that volume, true positives were still scarce, so the team moved to Isolation Forest. Labelling limitations in the training data pushed them towards unsupervised learning. Each observation point is one day of account activity, giving up to 30 points per account per month. They added features such as counts of successful and failed logons, and switched to z-scores instead of absolute feature values. The excerpt ends before the model's field results.
