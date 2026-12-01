---
title: "Outlier-Robust Variational Bayesian Smoothing with Decoupled Hierarchical Likelihoods"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39887"
tags: ["变分贝叶斯", "鲁棒平滑", "异常值剔除"]
---

# Outlier-Robust Variational Bayesian Smoothing with Decoupled Hierarchical Likelihoods

提出解耦自适应选择性异常值剔除平滑器，实现通道级噪声学习且每轮复杂度线性。

[阅读原文](https://arxiv.org/abs/2611.39887)

## 内容

arXiv:2611.39887v1 Announce Type: cross
Abstract: We present a decoupled adaptive selective outlier rejecting (D-ASOR) smoother for nonlinear state-space models with independent measurement channels and unknown nominal noise variances. By decoupling the nominal noise variance from the outlier likelihood, the hierarchical model enables robust channel-wise noise learning. Variational expectation--maximization combines nonlinear Gaussian smoothing with closed-form updates of outlier probabilities and noise parameters. Furthermore, we show that the direct influence of extreme outliers on nominal-variance learning vanishes under fixed variational quantities and model parameters. The proposed method admits linear per-iteration complexity in the measurement dimension. Experiments demonstrate improved estimation accuracy with competitive runtimes relative to existing robust adaptive methods.
