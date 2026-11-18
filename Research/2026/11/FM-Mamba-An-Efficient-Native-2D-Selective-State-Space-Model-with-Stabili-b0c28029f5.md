---
title: "FM-Mamba: An Efficient Native 2D Selective State Space Model with Stability-Aware Discretization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22061"
tags: ["FM-Mamba", "二维状态空间", "稳定性离散化"]
---

# FM-Mamba: An Efficient Native 2D Selective State Space Model with Stability-Aware Discretization

提出原生2D选择性状态空间模型FM-Mamba，基于Fornasini-Marchesini模型做双轴耦合递推，并给出步长稳定界的闭式约束与波前扫描实现。

[阅读原文](https://arxiv.org/abs/2611.22061)

## 内容

arXiv:2611.22061v1 Announce Type: cross
Abstract: When applied to two-dimensional features such as images, Mamba-based methods either flatten the feature map into 1D sequences and fuse multiple scans, which breaks spatial adjacency and multiplies computation, or recurse directly on the 2D grid but rescale the recurrence with a fixed input-independent factor and aggregate only the predecessors on a single anti-diagonal, leaving the discrete step unconstrained by 2D stability theory. We propose \textbf{FM-Mamba}, a native 2D selective state space model built on the general Fornasini--Marchesini (FM) model. Its coupled recurrence evolves along both spatial axes; cross-axis coupling induces a discrete diagonal-predecessor term $\tilde A\_0$, and two independent input-dependent step sizes $\Delta\_1(i,j)$, $\Delta\_2(i,j)$ govern propagation along the two axes, so that the coefficients adapt per position and per direction. A normalized ratio $r\_k=a\_{0,k}/(a\_{1,k}a\_{2,k})$ yields a closed-form piecewise bound on the two step sizes; when a configuration falls outside the stable interval the steps are projected onto this bound, and the criterion is re-verified per position after training, which suppresses systematic local amplification without global damping. The recurrence is executed by a dual-diagonal wavefront scan: each update gathers information from two anti-diagonals, and the input enters the current state through a single projection, so that neither training nor inference flattens the feature map. Code is available at https://github.com/BitSsm/FM-Mamba-Runtime
