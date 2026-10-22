---
title: "Compute-Optimal Scaling Laws for Spiking Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.15146"
tags: ["脉冲语言模型", "Scaling Law", "稀疏激活"]
---

# Compute-Optimal Scaling Laws for Spiking Language Models

首次对脉冲语言模型做Chinchilla式IsoFLOP标度研究，计算最优前沿指数约0.56，并量化脉冲稀疏带来的损失成本。

[阅读原文](https://arxiv.org/abs/2610.15146)

## 内容

arXiv:2610.15146v2 Announce Type: replace-cross
Abstract: Spiking neural networks target energy-efficient language modeling through sparse, binary activations, but the efficiency-accuracy tradeoff of spiking language models is uncharacterized at scale. We present the first Chinchilla-style IsoFLOP scaling study of a spiking language model, sweeping SpikeGPT-family models (RWKV backbone) from width 384 to 1536 across compute budgets from $3\times10^{17}$ to $10^{19}$ FLOPs on FineWeb-EDU. We report two findings. First, the compute-optimal frontier is $N\_{opt} \propto C^{0.56}$, close to the 0.50 that Hoffmann et al. report for dense Transformers, so spiking does not change how parameters and data should be traded off under a compute budget. Second, against non-spiking RWKV and Transformer baselines trained the same way, the loss gap splits into a backbone cost of about 0.16 nats that does not change with compute and a spiking cost that falls steadily with compute, from 0.34 to 0.23 nats over our range. These results give the first compute-optimal recipe for spiking language models and quantify the accuracy cost of their sparsity.
