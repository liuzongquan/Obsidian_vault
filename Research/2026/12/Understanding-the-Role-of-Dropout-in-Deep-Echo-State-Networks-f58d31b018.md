---
title: "Understanding the Role of Dropout in Deep Echo State Networks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 68
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05500"
tags: ["深度回声状态网络", "Dropout", "岭回归"]
---

# Understanding the Role of Dropout in Deep Echo State Networks

分析深度回声状态网络随机映射带来的共线特征问题，提出首个Dropout框架并给出闭式读出解。

[阅读原文](https://arxiv.org/abs/2612.05500)

## 内容

arXiv:2612.05500v1 Announce Type: cross
Abstract: Deep Echo State Networks (Deep ESNs) leverage hierarchical representations to capture multiple temporal scales efficiently. However, we show that the sequential application of randomized nonlinear mappings accumulates collinear features, deteriorates the condition number of the readout, and amplifies estimator variance. The standard closed form solution of Deep ESNs based on ridge regression fails to address these depth induced correlations. To address this, we formalize the first dropout framework for Deep ESNs. We derive a closed-form readout solution that acts as both a feature preconditioner and an adaptive variance penalty. We explore various dropout strategies, ranging from conventional fixed rates to dynamically calibrated rates based on linear and mutual information redundancy metrics at both intra layer and inter layer levels. Extensive evaluations on controlled benchmarks reveal that increasing the dropout rate in deeper layers acts as a powerful structural bias, dominating generalization improvements under noise. Furthermore, real-world energy forecasting experiments confirm the accuracy and computational efficiency of the proposed Deep ESN Dropout framework.
