---
title: "Representation Before Weighting: Semantic Retention in Frozen 3D Foundation-Model Fusion"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.12099"
tags: ["Top-20保留", "3D语义融合", "信息瓶颈"]
---

# Representation Before Weighting: Semantic Retention in Frozen 3D Foundation-Model Fusion

研究冻结3D基础模型融合中的Top-1瓶颈，保留Top-20语义使ScanNet200 HM IoU从28.5升至35.5。

[阅读原文](https://arxiv.org/abs/2609.12099)

## 内容

arXiv:2609.12099v2 Announce Type: replace
Abstract: Frozen foundation models are increasingly composed at inference time, yet a common implementation shortcut collapses each source to a Top-1 label before heterogeneous evidence can interact. We investigate this representation bottleneck in frozen two-source 3D semantic fusion, combining dense RegionPLC predictions with sparse cross-view promptable segmentation evidence. Source outputs, geometry, scene lists, vocabulary, and evaluation protocol are held fixed while the number of retained semantic alternatives is varied. Established information-theoretic results characterize hard routing as a deterministic information bottleneck and show that the total-variation error of normalized Top-$k$ retention equals the discarded probability mass. On 156 held-out ScanNet200 scenes, under a fixed uniform linear pool, Top-1 retention reaches 28.47 harmonic-mean (HM) IoU, Top-20 reaches 35.49, and Full retention reaches 34.87: keeping every alternative is worse than keeping twenty. Paired scene-level bootstrap comparisons show that Top-20 exceeds Top-10 by $+0.289$ HM (95\% CI $[+0.093,+0.475]$) and Full by $+0.617$ HM ($[+0.204,+1.086]$). The ordering also depends on the operator: under geometric pooling it reverses and Full retention is best, at 36.38 HM with a fit-selected exponent. Top-20 and Full differ on 9.57\% of valid points, exclusively at locations where the two sources disagree at Top-1. These changes yield 746,318 net point corrections and are associated with greater discarded dense-source tail mass. On 50 ScanNet++ validation scenes, distribution-preserving retention also outperforms Top-1, reaching up to 26.92 HM versus 23.02. Within ScanNet200 novel classes, Full favors the rarest frequency tertile, whereas Top-20 favors the most frequent tertile.
