---
title: "Sheaf-Based Federated Representation Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.10016"
tags: ["Sheaf-FRL", "联邦表示学习", "异构对齐"]
---

# Sheaf-Based Federated Representation Learning

用正交变换与等距嵌入对齐异构潜空间，提升联邦语义通信精度且不损失隐私精度。

[阅读原文](https://arxiv.org/abs/2608.10016)

## 内容

arXiv:2608.10016v2 Announce Type: replace-cross
Abstract: Heterogeneous federated systems require agents to learn and exchange informative representations despite differences in data distributions, model architectures, and latent dimensionalities. We propose Sheaf-based Federated Representation Learning (SFRL), a framework that jointly learns and aligns heterogeneous latent representations without sharing parameters, labels, or a single latent space. SFRL relates agent-specific latent spaces through learnable orthogonal transformations and isometric embeddings, promoting consistency via a sheaf-Laplacian gluing regularizer evaluated on a shared set of pilot samples. We develop Sheaf-FRL, a decentralized alternating algorithm combining local gradient updates with closed-form Procrustes updates of the alignment maps, and establish convergence guarantees in deterministic and stochastic settings. On collaborative classification with semantic communication across four datasets, under model and data heterogeneity, Sheaf-FRL improves communication accuracy over federated baselines at no cost in private accuracy, and is more robust to latent-space compression.
