---
title: "MixTraining: A Better Trade-Off Between Compute and Performance"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2502.19513"
tags: ["MixTraining", "半监督训练", "训练加速"]
---

# MixTraining: A Better Trade-Off Between Compute and Performance

提出在同一阶段内交替自监督与监督目标的MixTraining训练框架，ViT-Tiny在TinyImageNet上准确率绝对提升8.81%同时训练加速1.29倍。

[阅读原文](https://arxiv.org/abs/2502.19513)

## 内容

arXiv:2502.19513v3 Announce Type: replace-cross
Abstract: Integrating self-supervised learning (SSL) prior to supervised learning (SL) is a prevalent strategy for enhancing model performance, especially in scenarios with limited labeled data. Nonetheless, this approach inherently introduces a trade-off between computational efficiency and performance gains. Although SSL significantly improves representation learning, it necessitates an additional and often computationally expensive training phase, posing substantial overhead in resource-constrained environments. To mitigate these limitations, we propose MixTraining, a novel training framework designed to interleave multiple epochs of SSL and SL within a unified mixtraining phase. This phase enables a seamless transition between self-supervised and supervised objectives, facilitating enhanced synergy and improved overall accuracy. Additionally, MixTraining consolidates shared computational steps, thereby reducing redundant computations and lowering overall training latency. Comprehensive experimental evaluations demonstrate that MixTraining provides a superior trade-off between computational efficiency and model performance compared to conventional training pipelines. Specifically, on the TinyImageNet dataset using the ViT-Tiny model, MixTraining achieves an absolute accuracy improvement of 8.81% (a relative gain of 18.89%) while concurrently accelerating training by 1.29$\times$.
