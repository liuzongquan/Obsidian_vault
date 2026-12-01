---
title: "CoWeave: Identity-Specific Context Reasoning for Persistent Multi-Camera Tracking"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38993"
tags: ["CoWeave", "多相机跟踪", "身份决策"]
---

# CoWeave: Identity-Specific Context Reasoning for Persistent Multi-Camera Tracking

提出CoWeave统一分配评分、证据检索和记忆维护，在MTMMC上将全局身份F1从72.9提升到80.5。

[阅读原文](https://arxiv.org/abs/2611.38993)

## 内容

arXiv:2611.38993v1 Announce Type: new
Abstract: Multi-camera tracking must associate each cross-camera arrival with an identity and preserve that identity in memory. Two coupled failures undermine this process: shared context can support competing identity assignments equally, and incorrect memory attribution can propagate errors to later arrivals. We propose CoWeave, which unifies assignment scoring, evidence retrieval, and memory maintenance through a common identity decision loss. Candidate-conditioned scoring compares joint assignments using evidence that distinguishes them and allows unresolved outputs when committing is too costly. A budgeted reader selects historical sources by their predicted reduction in decision loss, sharing each source across active people without duplicate access. Memory stores each observation with revisable identity ownership and separately tracks the validity of its relations. On MTMMC, under a common causal stream and budget, CoWeave improves global identification F1 from 72.9 to 80.5 over causal GMT and reduces wrong arrivals from 5.9% to 2.5%. Among arrivals with 30 subsequent observations, the fraction remaining correct from arrival throughout follow-up rises from 67.0% to 82.1%. Gains also hold with each method's native front end and on WILDTRACK, MMPTrack, and DIVOTrack.
