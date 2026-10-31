---
title: "Meta-Initialization of Implicit Neural Representations to Accelerate Deformable Medical Image Registration"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.37965"
tags: ["INR", "元初始化", "医学配准"]
---

# Meta-Initialization of Implicit Neural Representations to Accelerate Deformable Medical Image Registration

比较Reptile与STRAINER两种元初始化方案对隐式神经表示医学配准的加速效果，早期迭代优于随机初始化。

[阅读原文](https://arxiv.org/abs/2610.37965)

## 内容

arXiv:2610.37965v1 Announce Type: new
Abstract: Implicit neural representation (INR) methods for deformable medical image registration require the network parameters to be optimized for each new image pair, making adaptation speed a practical limitation. This work investigates whether early adaptation can be accelerated using an initialization learned from a collection of previously solved registration tasks. We examine two schemes: Reptile meta-initialization and STRAINER transfer of the shared component of a coordinate network. KAN-IDIR is used as the base INR displacement-field model. Experiments are conducted on OASIS-1, with 364 consecutive pairs used for training and 49 pairs for test-time adaptation. Registration quality is evaluated using mean Dice and HD95, together with the fraction of voxels with a negative Jacobian determinant at iteration 1500. In the configurations studied, both schemes yield higher Dice and lower HD95 at early iterations than random initialization. Reptile numerically outperforms STRAINER under a small iteration budget, although their pretraining budgets are not matched. As the number of iterations increases, the differences between the schemes shrink. STRAINER pretraining takes 39-40 minutes, compared with 44.98 hours for Reptile.
