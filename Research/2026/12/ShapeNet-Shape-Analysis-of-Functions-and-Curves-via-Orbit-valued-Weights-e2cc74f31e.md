---
title: "ShapeNet: Shape Analysis of Functions and Curves via Orbit-valued Weights"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38291"
tags: ["ShapeNet", "形状分析", "弹性黎曼"]
---

# ShapeNet: Shape Analysis of Functions and Curves via Orbit-valued Weights

提出轨道值权重提取相位不变特征，把弹性配准与反向传播解耦，降低形状分析计算开销。

[阅读原文](https://arxiv.org/abs/2611.38291)

## 内容

arXiv:2611.38291v1 Announce Type: new
Abstract: The elastic Riemannian framework provides a principled geometry for the statistical analysis of functions and shapes, with the square-root velocity function representation enabling efficient computation. However, incorporating elastic registration into neural networks presents two challenges. First, the optimal alignment must be updated in each forward pass, adding substantial computational cost. Second, backpropagation through the selected alignment can be difficult because small changes in the learned representations may cause abrupt switches between optimal alignment paths, making the alignment map nonsmooth. Building on recent functional neural networks, we introduce orbit-valued weights to extract phase-invariant features for shape analysis. To reduce computational overhead, we develop a parametric family of warping functions together with tailored initialization strategies. The isometric nature of the group action further allows us to decouple alignment from backpropagation. We demonstrate the advantages of ShapeNet over existing methods on open and closed curves and real neuroimaging data, showing improved accuracy in curve alignment and representation learning at a fraction of the computational cost.
