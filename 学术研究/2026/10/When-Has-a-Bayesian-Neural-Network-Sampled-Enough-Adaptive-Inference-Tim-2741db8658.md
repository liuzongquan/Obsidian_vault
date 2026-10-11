---
title: "When Has a Bayesian Neural Network Sampled Enough? Adaptive Inference Time with Statistical Guarantees"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 76
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.12212"
tags: ["贝叶斯神经网络", "置信序列", "自适应采样"]
---

# When Has a Bayesian Neural Network Sampled Enough? Adaptive Inference Time with Statistical Guarantees

用置信序列动态决定贝叶斯网络每条输入的蒙特卡洛采样次数，在保持统计保证下降低整体时延。

[阅读原文](https://arxiv.org/abs/2610.12212)

## 内容

arXiv:2610.12212v1 Announce Type: new
Abstract: Bayesian neural network predictions are commonly approximated using a fixed number of Monte Carlo samples per input, without controlling the resulting error that comes from this finite sample. We propose the use of confidence sequences to dynamically determine how many samples are needed while maintaining statistical guarantees. We consider several ways in which predictive probabilities are used, including identifying the most likely class, approximating the full predictive distribution, and resolving probability-threshold decisions. Sampling stops once the corresponding decision can be made with the desired guarantee. Experiments show that the method allocates the computational budget efficiently, assigning more samples to ambiguous inputs than to easy inputs while preserving reliable decisions and reducing overall latency relative to a fixed Monte Carlo budget.
