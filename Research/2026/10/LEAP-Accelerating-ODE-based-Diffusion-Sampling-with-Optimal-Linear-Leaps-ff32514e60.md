---
title: "LEAP: Accelerating ODE-based Diffusion Sampling with Optimal Linear Leaps"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.25918"
tags: ["LEAP", "扩散采样加速", "ODE求解"]
---

# LEAP: Accelerating ODE-based Diffusion Sampling with Optimal Linear Leaps

论文提出LEAP以最小二乘最优线性跃迁近似未来状态，无需模型评估即可加速扩散采样，适用SD3.5与FLUX.1-dev。

[阅读原文](https://arxiv.org/abs/2610.25918)

## 内容

arXiv:2610.25918v1 Announce Type: new
Abstract: Diffusion models primarily rely on general-purpose ODE-based numerical methods for training-free accelerated sampling, but performance degrades with coarse time discretization. In this paper, we propose optimal linear leaps (LEAP), a specialized method grounded in theoretical and empirical investigations of sampling trajectory geometry. Built upon low-dimensionality and cross-trajectory consistency, LEAP formulates a supervised least-squares optimization problem within the local trajectory subspace, achieving a precise approximation of future states without model evaluations. Extensive experiments demonstrate that LEAP outperforms previous methods across diverse modalities, including text-to-image (Stable Diffusion 3.5, FLUX.1-dev) and image-to-3D (TRELLIS.2) generation. Furthermore, LEAP can be seamlessly integrated into existing solver-based methods, offering a plug-and-play enhancement for modern diffusion models. Code is available at https://github.com/zju-pi/LEAP.
