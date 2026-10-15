---
title: "Batch Bayesian Active Learning with Partial Batch Label Sampling"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2510.09877"
tags: ["ParBaLS", "贝叶斯主动学习", "EPIG"]
---

# Batch Bayesian Active Learning with Partial Batch Label Sampling

扩展贝叶斯决策理论推导部分批量标签采样ParBaLS，用于EPIG批量主动学习并提升性能。

[阅读原文](https://arxiv.org/abs/2510.09877)

## 内容

arXiv:2510.09877v4 Announce Type: replace-cross
Abstract: Over the past couple of decades, many active learning acquisition functions have been proposed, leaving practitioners with an unclear choice of which to use. Bayesian active learning offers principled objectives with explainable intuition, including Expected Error Reduction (EER), Expected Predictive Information Gain (EPIG), and Bayesian Active Learning by Disagreements (BALD). A key challenge of such methods is the difficulty of extending to the batch setting, leading to either computational challenges (BatchBALD) or dramatic performance drops (top-$B$ selection). In this work, we extend active learning's Bayesian Decision Theory framework to derive Partial Batch Label Sampling (ParBaLS) for the EPIG algorithm. We show experimentally that ParBaLS EPIG gives superior performance for a variety of datasets with different budgets using Bayesian logistic regression on embeddings from large pre-trained models. Our code is available at https://github.com/ADDAPT-ML/ParBaLS.
