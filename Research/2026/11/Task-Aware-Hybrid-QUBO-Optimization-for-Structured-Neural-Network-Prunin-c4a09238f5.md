---
title: "Task-Aware Hybrid QUBO Optimization for Structured Neural Network Pruning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.05856"
tags: ["QUBO", "结构化剪枝", "图像去噪"]
---

# Task-Aware Hybrid QUBO Optimization for Structured Neural Network Pruning

提出任务感知混合QUBO结构化滤波器剪枝，在SIDD去噪上提升PSNR/SSIM。

[阅读原文](https://arxiv.org/abs/2604.05856)

## 内容

arXiv:2604.05856v2 Announce Type: replace-cross
Abstract: Neural network pruning can be formulated as a combinatorial optimization problem, yet many existing approaches rely on independent filter-importance scores or simplified objective functions. In this work, we propose a Hybrid Quadratic Unconstrained Binary Optimization (QUBO) framework for structured filter pruning that combines task-aware sensitivity information with interactions between candidate filters. The formulation incorporates first-order Taylor sensitivity and Weight-Fisher sensitivity into the linear component of the objective and can additionally incorporate activation similarity into the quadratic interactions. To control the target pruning cardinality without introducing an explicit quadratic cardinality penalty, we use a binary search over the capacity incentive to identify a coefficient that empirically yields the target pruning cardinality. We further investigate a two-stage QUBO-Tensor-Train refinement strategy in which the QUBO solution initializes a gradient-free probabilistic optimizer to search for improved pruning masks using the downstream metric. Experiments on the SIDD image denoising task and a Half-UNet model show that the Hybrid QUBO achieves higher PSNR and SSIM than the evaluated Taylor and L1-based QUBO baselines at the studied pruning target. Multi-seed experiments under a fixed dataset protocol are used to assess robustness, while controlled sub-problem experiments demonstrate that Tensor-Train refinement becomes increasingly valuable as the combinatorial problem size grows. The results support Hybrid QUBO as a task-aware structured pruning framework for the evaluated setting, while also highlighting the computational and deployment limitations of mask-based pruning.
