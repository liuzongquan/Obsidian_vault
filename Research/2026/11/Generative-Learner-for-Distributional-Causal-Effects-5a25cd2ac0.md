---
title: "Generative Learner for Distributional Causal Effects"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2503.17894"
tags: ["分位数处理效应", "因果推断", "生成学习器"]
---

# Generative Learner for Distributional Causal Effects

提出多头分位数神经网络学习器估计条件处理效应分布，样本外MSE较GRF、DML、GAN降低5.4%-93.5%。

[阅读原文](https://arxiv.org/abs/2503.17894)

## 内容

arXiv:2503.17894v5 Announce Type: replace-cross
Abstract: We propose a generative learner for estimating conditional average treatment effects and characterizing the full distribution of these effects. The learner takes the form of a multi-head feed-forward neural network with three jointly estimated subnetworks: the propensity score, the conditional quantile function of the baseline outcome, and the conditional quantile treatment effect. Each quantile-indexed subnetwork combines a covariate representation with cosine quantile embeddings through element-wise multiplication. We then recover the conditional average treatment effect as an integral over conditional quantile treatment effects. Under the classical causal assumptions within the Neyman--Rubin potential outcomes framework, we find that the proposed generative learner reduces out-of-sample mean squared error relative to the generalized random forest, double machine learning, and generative adversarial networks, with gains ranging from 5.4% to 93.5% on average across experimental designs. In an empirical application, we formalize the Stefan--Boltzmann law within a unidirectional causal model and apply the method to publicly available stellar data. The estimated effects satisfy the restrictions the law implies.
