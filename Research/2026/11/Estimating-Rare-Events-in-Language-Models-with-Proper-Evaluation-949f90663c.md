---
title: "Estimating Rare Events in Language Models with Proper Evaluation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.18454"
tags: ["SPB损失", "稀有事件估计", "GA-AMLS"]
---

# Estimating Rare Events in Language Models with Proper Evaluation

提出SPB损失与GA-AMLS方法，在激活空间估计语言模型稀有失败概率并缓解零估计崩溃。

[阅读原文](https://arxiv.org/abs/2607.18454)

## 内容

arXiv:2607.18454v2 Announce Type: replace-cross
Abstract: Quantifying the risk of rare failures in language models, such as those triggered by adversarial distribution shifts or very large-scale deployments, requires estimating probabilities far too small for random sampling. While recent work has formalized low-probability estimation, existing pipelines remain fragile in the rarest regimes: standard evaluation losses can become unstable or poorly matched to asymmetric safety costs, and estimators can suffer zero-estimate collapse or systematic bias. In this work, we introduce the Shifted-Power Bregman (SPB) Loss, a proper scoring rule that remains finite for zero-estimates and offers tunable asymmetry between underestimation and overestimation penalties, making all estimators, including those whose estimates collapse to zero, comparable under an explicit cost profile. We also propose Gradient Activation Adaptive Multilevel Splitting (GA-AMLS), which adapts rare-event Monte Carlo methods to the continuous activation space of language models. Specifically, GA-AMLS uses a gradient-based MCMC kernel to navigate activation space, reducing zero-estimate failures of input-space search and replacing the independence assumptions of prior activation-space estimators with conditional sampling under an explicit, heavier-tailed activation prior. Experiments on small transformer models reveal distinct bias and cross-token dispersion profiles: GA-AMLS often outperforms the strongest baseline under symmetric evaluation, while methods with overestimation bias prevail under asymmetric penalties and have lower cross-token dispersion. Our findings highlight that estimator choice should be matched to deployment context. More broadly, our work establishes activation space as a tractable domain for rare-event estimation in language models, circumventing the brittleness of discrete input-space search.
