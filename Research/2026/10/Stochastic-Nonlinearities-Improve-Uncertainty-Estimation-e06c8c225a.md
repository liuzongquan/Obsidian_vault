---
title: "Stochastic Nonlinearities Improve Uncertainty Estimation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29875"
tags: ["随机激活", "不确定性估计", "OOD检测"]
---

# Stochastic Nonlinearities Improve Uncertainty Estimation

将随机激活切换重构为轻量不确定性估计机制，单模型即可获得预测多样性且保持主任务性能。

[阅读原文](https://arxiv.org/abs/2610.29875)

## 内容

arXiv:2610.29875v1 Announce Type: new
Abstract: Reliable uncertainty estimation is important across visual recognition tasks, providing information about the confidence and reliability of model predictions. Many uncertainty estimation methods obtain predictive diversity through mechanisms that can suppress intermediate features, perturb the input, or require substantial additional computation. Stochastic activation functions, where network units randomly select between multiple nonlinearities during a forward pass, have previously been used to improve optimization behavior, mitigate limitations of fixed ReLU activations, and increase output diversity. In this work, we reframe stochastic activation switching as a lightweight mechanism for uncertainty estimation. The proposed method samples between nonlinear activation functions, inducing predictive diversity while keeping intermediate feature pathways active. This enables uncertainty estimation from a single trained model without the training cost of ensembles, task-specific uncertainty heads, or architectural redesign. We evaluate the proposed approach across classification, semantic segmentation, and out-of-distribution detection using convolutional and transformer-based architectures on diverse datasets. Across these settings, stochastic activation switching improves uncertainty quality while preserving competitive primary-task performance, showing that stochastic nonlinearities provide an effective and information-preserving source of predictive variation for visual recognition.
