---
title: "Interpretability-by-Design with Accurate Locally Additive Models and Conditional Feature Effects"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.16503"
tags: ["CALMs", "可解释模型", "条件加性"]
---

# Interpretability-by-Design with Accurate Locally Additive Models and Conditional Feature Effects

提出条件可加局部模型，按特征交互条件分区使用多个单变量形状函数，精度接近GA²M且保留可审计性。

[阅读原文](https://arxiv.org/abs/2602.16503)

## 内容

arXiv:2602.16503v3 Announce Type: replace-cross
Abstract: Generalized additive models (GAMs) offer high interpretability through independent univariate feature effects but underfit when interactions are present in data. GA$^2$Ms add selected pairwise interactions, which improves accuracy, but sacrifices interpretability. We propose Conditionally Additive Local Models (CALMs), a new model class that narrows this trade-off: it stays close to GAMs in interpretability and close to GA$^2$Ms in accuracy. CALMs allow multiple univariate shape functions per feature, each active in different regions of the input space. These regions are defined independently for each feature as simple logical conditions (thresholds) on the features it interacts with. As a result, effects remain locally additive while varying across subregions to capture interactions. We further propose a principled distillation-based training pipeline that identifies homogeneous regions with limited interactions and fits interpretable shape functions via region-aware backfitting. Experiments on diverse classification and regression tasks show that CALMs never underperform GAMs, often beat them and achieve accuracy broadly comparable to GA$^2$Ms, while preserving the univariate auditability that GA$^2$Ms forfeit.
