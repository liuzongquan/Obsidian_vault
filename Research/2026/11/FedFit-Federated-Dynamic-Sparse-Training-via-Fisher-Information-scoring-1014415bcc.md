---
title: "FedFit: Federated Dynamic Sparse Training via Fisher Information scoring"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18643"
tags: ["FedFit", "联邦学习", "稀疏训练"]
---

# FedFit: Federated Dynamic Sparse Training via Fisher Information scoring

提出FedFit联邦动态稀疏训练，用Fisher信息矩阵二阶近似指导结构调整，缩小稀疏与稠密精度差距并保持通信效率。

[阅读原文](https://arxiv.org/abs/2611.18643)

## 内容

arXiv:2611.18643v1 Announce Type: cross
Abstract: Cross-device Federated Learning (FL) is frequently bottlenecked by the prohibitive memory and communication costs of training deep neural networks on resource-constrained edge hardware. While federated dynamic sparse training aims to alleviate these costs by adjusting sparse structures during training, existing methods rely on magnitude-based heuristics that are fundamentally ill-suited for the non-convergent, heterogeneous environments inherent to FL. To address this challenge, we propose FedFit, a federated dynamic sparse training framework that replaces simple heuristics with optimization-centric criteria for structure adjustment. By leveraging a second-order approximation of the loss landscape via the Fisher Information Matrix, FedFit enables precise and efficient structure adjustment without the overhead of explicit Hessian computation. Empirical evaluations across computer vision and natural language processing benchmarks demonstrate that FedFit significantly narrows the sparse-to-dense accuracy gap, outperforming state-of-the-art methods while maintaining high communication efficiency. Our code is available at https://github.com/Serena-28/Fedfit.git .
