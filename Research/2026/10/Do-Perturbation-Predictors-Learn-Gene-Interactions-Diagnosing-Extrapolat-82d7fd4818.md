---
title: "Do Perturbation Predictors Learn Gene Interactions? Diagnosing Extrapolation in Agentic Screening"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18880"
tags: ["扰动筛选", "基因交互", "外推诊断"]
---

# Do Perturbation Predictors Learn Gene Interactions? Diagnosing Extrapolation in Agentic Screening

比较八种扰动预测模型与加性基线，提出加性分歧信号诊断组合外推。

[阅读原文](https://arxiv.org/abs/2610.18880)

## 内容

arXiv:2610.18880v1 Announce Type: cross
Abstract: High-throughput perturbation screens increasingly use machine-learning models to predict the effects of gene combinations that were never measured. A difficult case arises when both genes in a test pair were seen individually during training, but their combination was not. In this setting, standard OOD methods often fail because neither gene appears unfamiliar on its own. We therefore compare each model prediction with a simple additive prediction obtained by summing the two observed single-gene effects. The difference between them, which we call additive disagreement (AD), measures how much extra interaction effect the model introduces for an unseen combination. Across eight prediction methods and three Perturb-seq datasets, specialised neural predictors do not consistently outperform this simple additive baseline. More importantly, predictions with larger deviations from the additive baseline tend to have larger errors. Conventional output-based and embedding-based confidence signals are inconsistent across datasets and models, whereas AD remains informative across all evaluated compositional settings. We further study how this signal can guide decisions in an agentic perturbation-screening workflow. The code is available at https://github.com/zygao930/OOD.
