---
title: "A high-dimensional spatial-physical coupling operator for generalizable super-resolution of three-dimensional turbulent flows"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22951"
tags: ["湍流超分", "空间物理耦合", "CNN"]
---

# A high-dimensional spatial-physical coupling operator for generalizable super-resolution of three-dimensional turbulent flows

论文提出空间-物理耦合算子，将卷积扩展到联合空间变量维度，用于三维湍流超分并提升零样本泛化。

[阅读原文](https://arxiv.org/abs/2611.22951)

## 内容

arXiv:2611.22951v1 Announce Type: cross
Abstract: Accurate representation of turbulent flows requires simultaneously capturing multi-scale spatial structures and the complex, nonlinear coupling between distinct physical quantities (\textit{e.g.}, velocity components and density). In practice, however, turbulent data are often constrained by low spatial resolution due to hardware limitations and computational costs. While current data-driven super-resolution methods have shown promise by learning mappings via convolutional neural networks (CNNs), they typically treat physical variables as independent channels. This simplified approach neglects intrinsic cross-variable correlations, causing models to struggle with high-fidelity reconstruction, particularly under extremely sparse conditions or in out-of-distribution regimes. To bridge this gap, we propose an architecture-agnostic spatial-physical coupling operator that extends the standard convolution into a joint spatial-variable dimension. Unlike conventional linear channel mixing, our framework constructs a unified spatial-physical representation within CNNs to explicitly capture local inter-variable interactions. By lifting features into a higher-dimensional manifold, this operator significantly enhances the model's representation capacity. Experiments demonstrate that this approach enables strong reconstruction performance and zero-shot generalization, offering a physics-aware inductive bias for super-resolution of three-dimensional turbulence. More broadly, this work suggests that high-dimensional operators offer a promising avenue for modeling intricate multi-scale turbulent flows.
