---
title: "DOSE: Dominance-Guided Ordinal Severity Estimation from Sparse Relative Annotations"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.39584"
tags: ["DOSE", "严重度估计", "相对标注"]
---

# DOSE: Dominance-Guided Ordinal Severity Estimation from Sparse Relative Annotations

提出DOSE从稀疏相对标注学习有序医学严重度，并校准为离散等级。

[阅读原文](https://arxiv.org/abs/2610.39584)

## 内容

arXiv:2610.39584v1 Announce Type: new
Abstract: Medical severity estimation commonly relies on absolute grade annotations, which are fundamentally ordinal, yet existing methods often treat the grades as independent categories. Learning-to-rank methods, which can be trained using relative annotations based on severity comparisons of image pairs, can provide continuous severity rankings but cannot directly predict discrete severity grades. We propose Dominance-guided Ordinal Severity Estimation from Sparse Relative Annotations (DOSE), a framework for learning ordinal medical severity from sparse pairwise comparisons without using absolute annotations. DOSE aggregates the observed comparisons through a global comparison graph to estimate a dominance score for each image. Differences between dominance scores set cumulative margins in the embedding space, so that pairs with larger estimated severity differences are separated more strongly, and also generate pseudo-pairs that supervise a scalar severity head alongside the observed comparisons. The learned continuous severity axis is converted into discrete grades via label-free score calibration, with tie-anchored segmentation as the main calibration method. In the experiment, DOSE consistently outperformed pairwise-ranking baselines on ACNE04, IDRiD, and LIMUC under different pair budgets. Code is available at https://github.com/TushirSahu/DOSE
