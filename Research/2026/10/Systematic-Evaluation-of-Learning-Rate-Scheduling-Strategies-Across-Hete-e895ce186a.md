---
title: "Systematic Evaluation of Learning Rate Scheduling Strategies Across Heterogeneous Architectures"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 66
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.08511"
tags: ["学习率调度", "CIFAR-10", "架构对比"]
---

# Systematic Evaluation of Learning Rate Scheduling Strategies Across Heterogeneous Architectures

在30种卷积与Transformer架构上自动注入25种调度器配置、评测3938个CIFAR-10模型变体，发现最优调度强依赖架构，余弦热重启与CyclicLR普遍更优。

[阅读原文](https://arxiv.org/abs/2607.08511)

## 内容

arXiv:2607.08511v2 Announce Type: replace-cross
Abstract: Choosing a learning rate scheduling strategy is critical to neural network training, but manual selection is costly and rarely exhaustive. While classical AutoML approaches often treat the scheduler as a secondary hyperparameter, we systematically investigate its impact on classification accuracy across a diverse pool of architectures. We evaluated 30 representative architectures from convolutional and transformer families within the LEMUR neural network dataset. Through automated source-code injection, we applied 25 scheduler configurations across nine PyTorch families, evaluating a total of 3,938 model variants on CIFAR-10. Our best configuration achieved a top-1 accuracy of 86.45%, with 237 variants exceeding 80%. The results show that the choice of scheduler depends heavily on the architecture: CosineAnnealingWarmRestarts and CyclicLR consistently outperform basic decay strategies. The resulting accuracy landscape, contributed to the LEMUR nn-dataset, provides a practical reference for principled scheduler selection.
