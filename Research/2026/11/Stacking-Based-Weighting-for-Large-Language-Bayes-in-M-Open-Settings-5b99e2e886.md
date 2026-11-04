---
title: "Stacking-Based Weighting for Large Language Bayes in M-Open Settings"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.03966"
tags: ["LLB", "模型堆叠", "ELBO"]
---

# Stacking-Based Weighting for Large Language Bayes in M-Open Settings

为Large Language Bayes提出基于ELBO的堆叠权重方法，模型误配时权重更分散，预测性能与贝叶斯模型平均相当。

[阅读原文](https://arxiv.org/abs/2611.03966)

## 内容

arXiv:2611.03966v1 Announce Type: cross
Abstract: Large Language Bayes (LLB) transforms a natural language problem description into a collection of candidate probabilistic programs and performs inference within each model, combining their predictions using Bayesian model averaging. While this provides a flexible framework for probabilistic inference without manual model specification, the resulting candidate model set is often misspecified in practice, and likelihood-based aggregation can concentrate on a single model, under-representing uncertainty across the sampled models. We propose a stacking-based aggregation method for LLB that selects model weights by optimizing predictive performance rather than marginal likelihood, while preserving the original language-model-driven model generation and within-model inference pipeline. Because leave-one-out predictive quantities are intractable in latent-variable models, we derive a variational lower bound that yields a tractable ELBO-based stacking objective. Across real-world probabilistic inference tasks, our method achieves comparable predictive performance to Bayesian model averaging while yielding more dispersed model weights, reducing concentration on a single candidate model under misspecification.
