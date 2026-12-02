---
title: "Temporal Relational Fingerprint-Guided Normality Learning for Time-Series Anomaly Detection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40311"
tags: ["时间序列", "异常检测", "ReFi-TS"]
---

# Temporal Relational Fingerprint-Guided Normality Learning for Time-Series Anomaly Detection

提出ReFi-TS把显式时序关系统计语义融入表示学习，VUS-PR较最强基线提升7%与3%。

[阅读原文](https://arxiv.org/abs/2611.40311)

## 内容

arXiv:2611.40311v2 Announce Type: replace-cross
Abstract: Effective time series anomaly detection (TSAD) relies on learning discriminative temporal representations that capture the underlying regularities of normal behaviors. However, existing representation-based methods predominantly rely on implicit feature similarities, which may fail to preserve contextual statistical relationships and intrinsic temporal structures. This obscures subtle anomaly patterns and hinders the characterization of heterogeneous normal behaviors. To address these limitations, we propose ReFi-TS, a novel method that integrates explicit temporal relational statistical semantics into deep representation learning for TSAD. Specifically, ReFi-TS constructs a five-dimensional Temporal Relational Fingerprint (ReFi) to characterize contextual statistical variations and intrinsic temporal structures for each patch. A bidirectional cross-view alignment mechanism is introduced to preserve these statistical semantics in deep patch representations. Furthermore, a ReFi-guided Comparator establishes correspondence between deep patch representations and statistical normal modes, while soft mode-conditional hypersphere learning constrains mode-specific representation distributions. During inference, ReFi-TS derives complementary anomaly evidence from deep representation discrepancy, global ReFi rarity, and local ReFi disaffinity, which is integrated through a two-stage fusion strategy. Extensive experiments on TSB-AD-U and TSB-AD-M demonstrate that ReFi-TS achieves the best performance across all evaluation metrics, improving VUS-PR over the strongest baselines by 7% and 3%, respectively, with only approximately 0.4M trainable parameters. Code is available at https://github.com/JunxinLu001/ReFi-TS.
