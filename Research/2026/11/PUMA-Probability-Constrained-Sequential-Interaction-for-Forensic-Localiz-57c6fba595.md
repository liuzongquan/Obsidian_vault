---
title: "PUMA: Probability-Constrained Sequential Interaction for Forensic Localization"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.13621"
tags: ["PUMA", "篡改定位", "最优传输"]
---

# PUMA: Probability-Constrained Sequential Interaction for Forensic Localization

提出PUMA用概率约束非平衡匹配与顺序交互融合语义与取证特征，COVERAGE、NIST16超已有结果。

[阅读原文](https://arxiv.org/abs/2611.13621)

## 内容

arXiv:2611.13621v1 Announce Type: new
Abstract: Image manipulation localization must jointly exploit semantic structure and noise-sensitive forensic evidence. However, the effects of spatial correspondence, matching quality, and interaction order are often conflated. Existing semantic-forensic fusion methods provide complementary representations, but do not explicitly preserve quality-mismatch information during spatial correspondence or adaptively select the order in which information is propagated across branches. We propose PUMA (Probability-constrained Unbalanced Matching and Aggregation), which combines spatially constrained unbalanced optimal transport with position-wise convex selection between two sequential operators through a shared positional interface. Before normalization, PUMA retains signed transport-mass residuals, constructs row-stochastic cross-branch and within-noise-branch operators, and updates noise features through a gated residual path. PUMA achieves strong localization results on four test sets, with scores on COVERAGE and NIST16 exceeding the published results of the representative methods listed in our comparison. The experiments support the utility of local matching states and adaptive sequential interaction for cross-source localization and several post-processing conditions.
