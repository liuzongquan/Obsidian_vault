---
title: "CROSS-TRACE: Cost-Sensitive Linkage Auditing for Heterogeneous Security Alerts under Uncertain Evidence"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04900"
tags: ["告警关联", "成本敏感审计", "假阳性率"]
---

# CROSS-TRACE: Cost-Sensitive Linkage Auditing for Heterogeneous Security Alerts under Uncertain Evidence

研究安全告警关联核验成本，给出在关联答复可能出错时的有限总体界，构造样例中合并误报率区间为5.25%-10.25%。

[阅读原文](https://arxiv.org/abs/2612.04900)

## 内容

arXiv:2612.04900v1 Announce Type: cross
Abstract: Two security monitors may report alarms without recording whether they refer to the same event. We study the cost of checking those links before deciding whether the monitors' combined benign false-alarm rate meets a specified limit. Using constructed pairings of HAI industrial scores and CIC-IDS2017 network scores, we examine exact finite-population bounds when the second monitor's alarm total is uncertain and some linkage replies may be incorrect. A cost-sensitive planner chooses the next record to inspect, but its predictions cannot alter the conditions for a valid decision. With 400 constructed benign pairs, the same marginal alarm counts allow combined false-positive rates between 5.25% and 10.25%. Active ordering can reduce verification work relative to random inspection, although a cheapest-first rule performs as well or better in some scenarios. The experiments establish properties of a controlled linkage audit, not independent corroboration or field performance.
