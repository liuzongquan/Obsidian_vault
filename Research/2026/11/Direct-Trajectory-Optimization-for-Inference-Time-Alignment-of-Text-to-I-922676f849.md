---
title: "Direct Trajectory Optimization for Inference-Time Alignment of Text-to-Image Diffusion Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11821"
tags: ["DTO", "扩散模型对齐", "轨迹优化"]
---

# Direct Trajectory Optimization for Inference-Time Alignment of Text-to-Image Diffusion Models

提出免训练的直接轨迹优化DTO，直接优化采样轨迹的中间分数与噪声，避免穿越去噪网络反传并给出奖励提升的理论保证。

[阅读原文](https://arxiv.org/abs/2611.11821)

## 内容

arXiv:2611.11821v1 Announce Type: cross
Abstract: Alignment of text-to-image diffusion models with reward functions is a key challenge in controllable generation. Existing approaches typically rely on optimizing model inputs or fine-tuning denoising networks, which requires computationally expensive backpropagation through large denoising models. In this work, we propose Direct Trajectory Optimization (DTO), a training-free framework that performs alignment by directly optimizing the sampling trajectory of diffusion models. Specifically, DTO treats intermediate denoising scores and sampled noise as the optimization variables, eliminating the need for gradients through the denoising network. To mitigate the out-of-distribution problem, we introduce Reward-Optimized Score Guidance, which interpolates between the optimized scores and the pretrained model predictions to stabilize sampling, while providing a provable theoretical guarantee of reward improvement under constrained distributions. Empirically, DTO improves alignment performance across three diffusion models on two benchmarks, outperforming existing inference-time alignment methods while maintaining high efficiency. These results suggest that trajectory-level optimization is a promising direction for efficient and effective diffusion model alignment.
