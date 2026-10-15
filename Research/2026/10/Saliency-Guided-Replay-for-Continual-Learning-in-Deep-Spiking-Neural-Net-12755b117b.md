---
title: "Saliency-Guided Replay for Continual Learning in Deep Spiking Neural Networks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17998"
tags: ["脉冲神经网络", "持续学习", "显著性回放"]
---

# Saliency-Guided Replay for Continual Learning in Deep Spiking Neural Networks

将经验打包回放与脉冲激活图结合，在Split CIFAR上改善SNN精度-内存权衡。

[阅读原文](https://arxiv.org/abs/2610.17998)

## 内容

arXiv:2610.17998v1 Announce Type: cross
Abstract: Spiking Neural Networks (SNNs) are promising for energy-efficient neuromorphic computing, but they still suffer from catastrophic forgetting when learning tasks sequentially. This work investigates the integration of Experience Packing and Replay (EPR) as a memory-efficient continual learning strategy for deep SNNs under low-latency constraints. The proposed framework combines Batch Normalization Through Time stabilized VGG9 SNNs with Spike Activation Maps (SAM), which provide forward-only explanations based on spike activity. These explanations are temporally aggregated into spatial attention maps and used to select the most informative image patches for replay, instead of storing full images. Experiments on Split CIFAR10 and Split CIFAR100 show that SAM-guided EPR improves the accuracy-memory trade-off under tight memory budgets, and remains competitive while requiring substantially less storage.
