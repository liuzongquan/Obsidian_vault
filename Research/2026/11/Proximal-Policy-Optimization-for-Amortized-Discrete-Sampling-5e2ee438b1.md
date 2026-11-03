---
title: "Proximal Policy Optimization for Amortized Discrete Sampling"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.15793"
tags: ["GFlowNet", "PPO", "离散采样"]
---

# Proximal Policy Optimization for Amortized Discrete Sampling

首次推导并将PPO应用于GFlowNet训练，在合成能量与分子图生成上收敛更快、数据效率更高。

[阅读原文](https://arxiv.org/abs/2606.15793)

## 内容

arXiv:2606.15793v2 Announce Type: replace-cross
Abstract: This paper explores policy gradient algorithms for training stochastic policies to sample from structured discrete probability distributions under the Generative Flow Network (GFlowNet) framework. Building on extensive theoretical connections between GFlowNets and entropy-regularized reinforcement learning, we derive equivalents of standard policy gradient algorithms for training GFlowNets, as well as experimentally explore their various methodological aspects, including baseline training and advantage estimation. Most importantly, our work is the first to derive and successfully apply proximal policy optimization to GFlowNets, showing its improved convergence speed and data efficiency compared to standard GFlowNet training objectives on benchmarks ranging from synthetic energies to molecular graph generation.
