---
title: "Temporal Periodic Image Registration with Implicit Neural Representations"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21845"
tags: ["时序INR", "图像配准", "周期性"]
---

# Temporal Periodic Image Registration with Implicit Neural Representations

论文提出Temporal-IDIR，用单个隐式神经表示建模周期时序形变，DIR-LAB上TRE 1.03mm。

[阅读原文](https://arxiv.org/abs/2610.21845)

## 内容

arXiv:2610.21845v1 Announce Type: new
Abstract: Implicit Neural Representations (INRs) have recently gained popularity for their ability to model functions using simple and lightweight networks. These methods have also proven effective in deformable image registration. In this work, we extend INRs for deformable image registration to the domain of temporal image registration, focusing on periodic temporal image sequences. Our approach, Temporal-IDIR, optimizes a single INR to model deformations across all frames in a temporal image sequence simultaneously, allowing for self-regularization through its own deformation predictions. To achieve this, we introduce a temporal consistency loss that penalizes discrepancies between direct source-to-target transformations and those traversing intermediate frames. We evaluate our framework on the DIR-LAB dataset, using the target registration error (TRE) between annotated and moved landmarks as the metric. Here, we achieve a TRE of 1.03 mm, outperforming other INR-based registration methods. Additionally, our framework supports smooth interpolation between time frames by estimating deformations between the given input frames. Code is publicly available at https://github.com/MMLowes/Temporal\_INR.
