---
title: "Equidistribution of Solution Gradients in Physics-Informed Neural Networks via Coordinate Transformations"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09053"
tags: ["CTPINN", "坐标变换", "PINN"]
---

# Equidistribution of Solution Gradients in Physics-Informed Neural Networks via Coordinate Transformations

提出坐标变换PINN把物理域映射到解近似仿射的计算域，显式与隐式两种构造改善含陡梯度PDE的精度。

[阅读原文](https://arxiv.org/abs/2611.09053)

## 内容

arXiv:2611.09053v1 Announce Type: cross
Abstract: Physics-Informed Neural Networks (PINNs) often struggle to approximate solutions with sharp gradients due to optimization difficulties and spectral bias. Motivated by the principle of gradient equidistribution from the stretching approach in grid generation, which redistributes solution gradients to reduce functional complexity, we propose Coordinate Transformation PINNs (CTPINNs), which incorporate learnable coordinate transformations to map the physical domain into a computational domain where the physical solutions become approximately affine, making them easier for neural networks to learn. We propose two constructions of the transformation: an explicit construction based on Majorants and an implicit construction based on invertable neural networks. Experimentally, the explicit construction can improve accuracy for PDEs with available explicit coordinate transformations, and the implicit construction can be combined with other advanced PINN models as an efficient plug-in module to improve performance across a range of challenging PDE benchmarks.
