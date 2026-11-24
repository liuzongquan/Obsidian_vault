---
title: "Proxy-Based Approximation of Shapley and Banzhaf Interactions"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.22738"
tags: ["ProxySHAP", "Shapley交互", "代理模型"]
---

# Proxy-Based Approximation of Shapley and Banzhaf Interactions

提出ProxySHAP，用树代理模型加残差校正估计Shapley与Banzhaf交互，并给出多项式时间精确算法。

[阅读原文](https://arxiv.org/abs/2605.22738)

## 内容

arXiv:2605.22738v3 Announce Type: replace-cross
Abstract: Shapley and Banzhaf interactions capture the complex dynamics inherent in modern machine learning applications. However, current estimators for these higher-order interactions trade off between speed and accuracy. To overcome this limitation, we introduce ProxySHAP. ProxySHAP reconciles the high sample efficiency of tree-based proxy models with a situational residual correction recovering consistency. On a theoretical level, we derive a polynomial-time generalization of interventional TreeSHAP that computes exact interaction indices for tree ensembles, thereby bypassing exponential tree-depth dependencies in prior methods. Furthermore, we formally analyze the residual adjustment strategy, characterizing the specific conditions under which Maximum Sample Reuse (MSR) corrects proxy bias without its variance scaling exponentially with interaction size. Extensive benchmarking demonstrates that ProxySHAP sets a new state-of-the-art standard for approximation quality, including in large-scale applications with thousands of features. By achieving the lowest error in both small- and large-budget regimes, ProxySHAP significantly outperforms the prior best estimators ProxySPEX and KernelSHAP-IQ, while also delivering superior performance on downstream explainability tasks.
