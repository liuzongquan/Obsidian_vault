---
title: "Data-informed Adaptation of Foundation Models for Causal Effect Estimation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11504"
tags: ["MoE-Learner", "变差函数", "因果估计"]
---

# Data-informed Adaptation of Foundation Models for Causal Effect Estimation

用数据嵌入的变差函数作为无反事实路由器选择因果专家，在IHDP、ACIC、Lalonde上取得最佳平均排名。

[阅读原文](https://arxiv.org/abs/2611.11504)

## 内容

arXiv:2611.11504v1 Announce Type: cross
Abstract: Due to the fundamental problem of causal inference -- the impossibility of observing counterfactual outcomes -- there is always a gap between the training goal (outcome, propensity) and the inference target (CATE, ATE). Traditional causal effect estimation revolves around setting assumptions, selecting identification strategies, and choosing causal estimators, while more recently, Causal Foundation Models (CFMs), built on Prior-Data-Fitted Networks (PFNs), ease this process by pretraining on massive synthetic prior datasets. Despite their success, such amortization makes causal inference less transparent, obscuring which assumptions the model implicitly relies on for a given dataset. The high diversity of real-world data-generating processes (DGPs) and Structural Causal Models (SCMs) makes it hard to know, a priori, which causal inference strategy is compatible with a given dataset. In this work, we focus on this compatibility between an observational dataset and method-specific assumptions, and find that geometric characteristics of data embeddings -- specifically, the variogram -- provide a useful signal of whether a given causal estimation strategy is appropriate. We develop MoE-Learner, a mixture-of-causal-experts framework that embeds a dataset under multiple assumption-specific views and uses the variogram as a counterfactual-free router to assess each expert's validity. Rather than eliminating causal assumptions, this shifts their validation from a fixed, a priori choice to a criterion that can be checked directly from data geometry. MoE-Learner achieves the best average rank on benchmark datasets (IHDP, ACIC, Lalonde). Being orthogonal to (causal) foundation models, our method builds a bridge from data characteristics to causal estimation strategy rather than proposing another CFM.
