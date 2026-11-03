---
title: "The Weight Gram Matrix Captures Sequential Feature Linearization in Deep Networks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.06258"
tags: ["权重Gram矩阵", "特征学习", "神经坍缩"]
---

# The Weight Gram Matrix Captures Sequential Feature Linearization in Deep Networks

提出特征学习方程，指出权重Gram矩阵刻画特征线性化，统一解释神经坍缩与生成模型线性插值等现象。

[阅读原文](https://arxiv.org/abs/2605.06258)

## 内容

arXiv:2605.06258v2 Announce Type: replace-cross
Abstract: Understanding how deep neural networks learn representations remains a central challenge in machine learning theory. In this work, we propose a feature-centric framework for analyzing neural network training by relating weight updates to feature evolution. We introduce a simple identity, the Feature Learning Equation, which identifies the weight Gram matrix as the key object capturing feature dynamics. This enables us to interpret gradient descent as implicitly inducing a hypothetical evolution of features, whose covariance structure, termed the Virtual Covariance, characterizes how representations evolve during training. Building on this perspective, we introduce Target Linearity, a measure quantifying the linear alignment between features and targets. By analyzing the training and layer-wise dynamics, we show that deep networks learn to sequentially transform representations toward target-linear structure. This linearization perspective provides a unified interpretation of several empirical phenomena, including Neural Collapse and linear interpolation in generative models.
