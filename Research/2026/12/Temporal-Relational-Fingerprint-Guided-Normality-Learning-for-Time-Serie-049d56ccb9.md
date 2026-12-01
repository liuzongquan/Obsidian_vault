---
title: "Temporal Relational Fingerprint-Guided Normality Learning for Time-Series Anomaly Detection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40311"
tags: ["ReFi-TS", "时序异常检测", "关系指纹"]
---

# Temporal Relational Fingerprint-Guided Normality Learning for Time-Series Anomaly Detection

提出融合五维时序关系指纹的异常检测框架，VUS-PR较最强基线提升7和3个百分点。

[阅读原文](https://arxiv.org/abs/2611.40311)

## 内容

arXiv:2611.40311v1 Announce Type: cross
Abstract: Effective time series anomaly detection (TSAD) relies on learning discriminative temporal representations that capture the underlying regularities of normal behaviors. However, existing representation-based methods predominantly rely on implicit feature similarities, which may fail to preserve contextual statistical relationships and intrinsic temporal structures. This limitation can obscure subtle anomaly patterns and hinder the characterization of heterogeneous normal behaviors. To address these limitations, we propose ReFi-TS, a novel framework that integrates explicit temporal relational statistical semantics into deep representation learning for TSAD. Specifically, ReFi-TS constructs a five-dimensional Temporal Relational Fingerprint (ReFi) to characterize contextual statistical variations and intrinsic temporal structures for each patch. A bidirectional cross-view alignment mechanism is introduced to preserve these statistical semantics in deep patch representations. Furthermore, a ReFi-guided Comparator establishes correspondence between deep patch representations and statistical normal modes, while soft mode-conditioned hypersphere regularization constrains mode-specific representation distributions. During inference, ReFi-TS derives complementary anomaly evidence from deep representation discrepancy, global ReFi rarity, and local ReFi disaffinity, which is integrated through a two-stage fusion strategy. Extensive experiments on TSB-AD-U and TSB-AD-M demonstrate that ReFi-TS achieves the best performance across all evaluation metrics, improving VUS-PR over the strongest baselines by 7 and 3 percentage points, respectively, with only approximately 0.4M trainable parameters. Code is available at https://github.com/JunxinLu001/ReFi-TS.
