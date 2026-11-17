---
title: "Variational Trajectory Optimization of Anisotropic Diffusion Schedules"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.19512"
tags: ["各向异性噪声", "扩散调度", "变分优化"]
---

# Variational Trajectory Optimization of Anisotropic Diffusion Schedules

提出可学习的矩阵值各向异性噪声调度与轨迹级训练目标，低NFE下FID改善最明显。

[阅读原文](https://arxiv.org/abs/2602.19512)

## 内容

arXiv:2602.19512v2 Announce Type: replace-cross
Abstract: We introduce a variational framework for diffusion models with anisotropic noise schedules parameterized by a matrix-valued path $M\_t(\theta)$ that allocates noise across subspaces. Central to our framework is a trajectory-level objective that jointly trains the score network and \emph{learns} $M\_t(\theta)$, which encompasses general parameterization classes of matrix-valued noise schedules. We further derive an estimator for $\partial\_\theta \nabla \log p\_t$ that enables efficient optimization of the $M\_t(\theta)$ schedule. For inference, we develop an efficiently-implementable reverse-ODE solver that is an anisotropic generalization of the second-order Heun discretization algorithm. Across CIFAR-10, AFHQv2, FFHQ, and ImageNet-64, our method consistently improves FID with largest gains at low NFE. Code is available at https://github.com/kilonova801/anisotropic-diffusion.
