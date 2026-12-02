---
title: "ODySE: Evidence-Selected Minority-Aware Ranking for Pluralistic Preferences"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01442"
tags: ["ODySE", "少数偏好", "排序公平"]
---

# ODySE: Evidence-Selected Minority-Aware Ranking for Pluralistic Preferences

提出ODySE排序方法，用正则化原型残差保留少数群体偏好；六数据集最差组Kendall相关达0.723，高于HJA的0.602。

[阅读原文](https://arxiv.org/abs/2612.01442)

## 内容

arXiv:2612.01442v1 Announce Type: new
Abstract: A single population ranking learned from pairwise judgments can be accurate on average while erasing coherent minority preferences; unrestricted per-rater models instead overfit sparse comparisons. We introduce \odysse{} (\emph{Orthogonal Dyadic Signal Estimation}), which learns regularized prototype-level residuals around a shared population anchor and selects more flexible reward representations using held-out evidence. Our aim is to recover underserved group orderings while retaining population-ranking fidelity. Across six image datasets and four controlled disagreement regimes, \odysse{} achieves the highest mean worst-group Kendall correlation ($.723$ versus $.602$ for HJA), with near-pooled global fidelity ($.747$ versus $.751$). In a 55-rater study, its fixed feature-conditioned reference reduces high-opposition cohort NLL (20\% of raters with the most training disagreements; $+.0174$) and worst-20\% rater NLL ($+.0085$) relative to Bayesian-CJ, with nominal 95\% bootstrap intervals excluding zero. The rater-macro NLL gain is smaller and inconclusive ($+.0053$); the rater-macro Brier score also improves. These results support recovery of heterogeneous rankings in controlled settings and targeted predictive gains in human judgments that a consensus ranking serves poorly, without establishing stable human preference groups.
