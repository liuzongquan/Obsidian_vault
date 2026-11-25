---
title: "Smooth Essential-Manifold Residuals for View-Graph Calibration"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32540"
tags: ["本质矩阵", "相机标定", "残差"]
---

# Smooth Essential-Manifold Residuals for View-Graph Calibration

将本质流形距离化简为光滑二维残差，使高斯牛顿满秩、无需逐边SVD并收敛更快。

[阅读原文](https://arxiv.org/abs/2611.32540)

## 内容

arXiv:2611.32540v1 Announce Type: new
Abstract: View-graph calibration jointly estimates camera intrinsics from multiple pairwise fundamental matrices. The correct intrinsics transform each fundamental matrix into an essential matrix, casting the calibration problem as minimizing the distance to the essential manifold. We study how to represent this objective for nonlinear least squares. The conventional singular-value formulation collapses two independent essential-matrix constraints into one scalar residual. Its per-edge Gauss-Newton model is therefore rank deficient, which leads to poor convergence. We instead derive an isometric reduction to 2x2 matrices, where each branch of the nonlinear essential-matrix constraint becomes a linear subspace. This reduction yields a smooth two-dimensional residual whose squared norm is exactly the original manifold distance, whose Gauss-Newton approximation is generically full rank, and whose evaluation requires no per-edge singular value decomposition. Experiments show that the new residual retains the estimation accuracy of the geometric objective while converging in fewer, computationally cheaper iterations. Combined with robust initialization and optimization, it achieves state-of-the-art view-graph calibration accuracy at a runtime comparable to inexpensive algebraic objectives.
