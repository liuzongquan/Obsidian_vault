---
title: "Predictive Self-Supervised Learning Provably Identifies Stochastic Signals under Nuisance"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.37789"
tags: ["自监督学习", "可辨识性", "潜变量"]
---

# Predictive Self-Supervised Learning Provably Identifies Stochastic Signals under Nuisance

证明预测式自监督可通过互信息最大化与分布匹配，在干扰下辨识随机信号。

[阅读原文](https://arxiv.org/abs/2609.37789)

## 内容

arXiv:2609.37789v2 Announce Type: replace-cross
Abstract: Self-supervised learning (SSL) by predicting in latent space, without generating the input data itself, learns highly abstract, useful representations. Intuitively, this success is often attributed to its ability to discard nuisance information that is irrelevant to prediction. However, this poses a conundrum: both stochastic variation in a prediction-relevant latent signal and true nuisance make observations partly unpredictable; how could they be distinguished? Surprisingly, we prove that common SSL methods can achieve exactly this, by implicitly instantiating a latent-variable model with stochastic dynamics and observation-private nuisance. We trace their ability to recover the stochastic signal to two complementary principles: Predictive mutual information maximization ensures that representations retain the information needed for prediction, while latent distribution matching constrains how this information is encoded, thereby making the retained signal identifiable. We confirm this identifiability result in simulations for Gaussian predictors, which recover the true signal up to an affine transformation even in dynamic, nuisance-laden environments.
