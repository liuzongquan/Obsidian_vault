---
title: "Soft Mixture of Quantum Experts for Hybrid Quantum-Classical Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24798"
tags: ["Soft-MoQE", "量子机器学习", "专家混合"]
---

# Soft Mixture of Quantum Experts for Hybrid Quantum-Classical Learning

提出软混合量子专家架构，用经典门控网络对固定量子特征映射加权，避免变分量子训练，在三个任务上接近可训练量子网络且训练成本低数个量级。

[阅读原文](https://arxiv.org/abs/2611.24798)

## 内容

arXiv:2611.24798v2 Announce Type: replace-cross
Abstract: Quantum Machine Learning (QML) has attracted increasing interest as a possible route to construct feature representations that are difficult to reproduce with classical models. However, near-term QML architectures based on trainable parametrized quantum circuits remain affected by limited hardware resources, noise, and severe optimization difficulties such as barren plateaus. In this work we propose Soft-MoQE, a Soft Mixture of Quantum Experts architecture that replaces variational quantum training with the input-dependent selection and combination of fixed quantum feature maps. The model is composed of a heterogeneous pool of non-trainable quantum circuits, each defining a distinct embedding, and a classical gating network that learns how to weight these embeddings for each data point. We benchmark Soft-MoQE on three PCA-reduced tasks: MNIST parity, MNIST 10-class, and FashionMNIST. Soft-MoQE outperforms the single best expert, the uniform average of all experts and a linear baseline, achieving task-dependent performance comparable to that of a trainable quantum neural network, without optimizing any quantum parameter and with a quantum training cost that is lower by orders of magnitude. The analysis of the class- conditioned expert usage shows that the learned routing combines a few experts for each input, with a selection that depends on the class. These results support the learned routing among fixed quantum circuits as a trainability-aware design principle for hybrid QML.
