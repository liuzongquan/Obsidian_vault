---
title: "Neural Activity Synchronization-Based Fast Local Learnable Spiking Neural Network Architecture"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11053"
tags: ["脉冲神经网络", "局部学习", "MNIST"]
---

# Neural Activity Synchronization-Based Fast Local Learnable Spiking Neural Network Architecture

提出基于神经活动同步的SNN局部学习框架，免反向传播，MNIST达97.78%。

[阅读原文](https://arxiv.org/abs/2611.11053)

## 内容

arXiv:2611.11053v1 Announce Type: cross
Abstract: Implementing intelligent learning systems on low- power edge devices is challenging due to the high compu- tational complexity, training latency, and energy demands of traditional Artificial Neural Networks (ANNs). Spiking Neural Networks (SNNs), biologically plausible and spike-driven, come as an alternative. However, SNN training commonly relies on backpropagation through time (BPTT), which is computationally expensive, inherently global, and unsuitable for battery-driven devices. This work proposes a novel local learning framework for multi-layered SNNs inspired by Neural Activity Synchronization (NAS). Each layer updates its own weights using locally com- puted gradients. No gradient backpropagation is needed. This significantly reduces computational complexity, training latency, and energy consumption. The proposed SNN model is trained and evaluated on the MNIST dataset, achieving a classification accuracy of 97.78%. The model is also analyzed with Gaussian and salt-and-pepper noise, demonstrating robust performance across different noise levels.
