---
title: "Bayesian Optimization in Sequence-to-Architecture Latent Space for Zero-Shot NAS"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.06167"
tags: ["零样本NAS", "贝叶斯优化", "VAE隐空间"]
---

# Bayesian Optimization in Sequence-to-Architecture Latent Space for Zero-Shot NAS

用VAE隐空间重构前缀编码并把多代理标量化，将贝叶斯优化引入零样本NAS，单卡8小时搜出三任务SOTA架构。

[阅读原文](https://arxiv.org/abs/2610.06167)

## 内容

arXiv:2610.06167v2 Announce Type: replace
Abstract: Zero-shot Neural Architecture Search removes the prohibitive cost of traditional NAS, but its search process is typically based on the evolutionary algorithm (EA); lacking an explicit model of the objective, it often resorts to a near-random search through mutation. Bayesian Optimization offers a principled alternative by modeling the objective and aggregating information across iterations, but scales poorly to the high-dimensional, discrete, graph-structured spaces of modern NAS, restricting its use to only small networks. In this paper, we bring Bayesian Optimization to zero-shot NAS for large-scale architectures by learning a latent space via a Variational Autoencoder trained to reconstruct a novel prefix encoding of architectures and propose a proxy scalarization that combines several zero-shot proxies into a single Bayesian Optimization objective. After only 10,000 iterations of the proposed search algorithm (8 hours on a single GPU), our method found a network architecture which under the given model parameter count constraints achieves state-of-the-art results on three separate tasks -- image classification, object detection and semantic segmentation.
