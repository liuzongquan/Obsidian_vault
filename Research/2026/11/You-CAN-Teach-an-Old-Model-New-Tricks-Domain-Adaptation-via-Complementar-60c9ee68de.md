---
title: "You CAN Teach an Old Model New Tricks: Domain Adaptation via Complementary Subspace Expansion"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35672"
tags: ["CoSE", "域适配", "检索编码器"]
---

# You CAN Teach an Old Model New Tricks: Domain Adaptation via Complementary Subspace Expansion

提出互补子空间扩展CoSE，冻结原编码器并追加互补通道，用推理时混合权重平衡领域与通用检索。

[阅读原文](https://arxiv.org/abs/2611.35672)

## 内容

arXiv:2611.35672v1 Announce Type: cross
Abstract: Adapting a deployed retrieval encoder can improve domain quality while degrading general retrieval and making existing corpus embeddings incompatible. We introduce \textbf{Complementary Subspace Expansion (CoSE)}, which preserves the frozen encoder's output and appends a complementary channel trained with both blended and standalone retrieval losses. An inference-time blending weight controls the domain--general trade-off, with a frozen endpoint that preserves every legacy score. Across four domains and three seeds, CoSE trains $6.4$M parameters and keeps all reported general benchmark means across three training seeds within $4.8$ percentage points of Frozen at equal channel weighting, while validation-selected weights improve domain retrieval over Frozen. Complementary-channel truncation and partial branching provide storage and encoding-cost trade-offs. Serving benchmarks and comparisons with two-table alternatives characterize the deployment trade-off: CoSE retains an auditable legacy-score endpoint within one expanded representation, at the cost of additional compute and corpus backfill.
