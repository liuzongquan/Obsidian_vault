---
title: "Rendering Measures Curvedness: An Exact Spherical-Averaging Identity for Multi-View Normal-Map Structure Tensors"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01641"
tags: ["球面平均恒等式", "曲率不变量", "法线图"]
---

# Rendering Measures Curvedness: An Exact Spherical-Averaging Identity for Multi-View Normal-Map Structure Tensors

证明多视角法线图结构张量迹的球面平均期望等于4/3倍曲率平方，并分析视角分布影响。

[阅读原文](https://arxiv.org/abs/2612.01641)

## 内容

arXiv:2612.01641v1 Announce Type: new
Abstract: Many 3D vision pipelines compute surface saliency by rendering a shape from many viewpoints, applying a 2D detector to each image, and aggregating the responses back onto the surface. The geometric quantity that such an aggregate measures is usually left implicit. In this work, we study this procedure for the trace of the structure tensor computed on rendered normal maps. Under orthographic projection and viewing directions distributed uniformly on $S^2$, we prove that the expected response at a surface point $q$ equals $\frac{2}{3}\|\mathrm{d}N\_q\|\_F^2=\frac{2}{3}(\kappa\_1^2+\kappa\_2^2)$. This value is a classical curvature invariant, and it equals $\frac{4}{3}$ times the squared curvedness. The same spherical moments give closed forms for the classical Harris response and for the variance of an estimate from a finite set of views. The expected Harris response also depends on the Gaussian curvature. The relative variance of a single view is bounded independently of the shape, so a fixed number of views reaches a given accuracy on every smooth surface. On analytic surfaces, the measured constant agrees with the prediction to within 1%. We also measure how the identity changes under non-uniform views, self-occlusion, and image sampling. Under non-uniform views and self-occlusion, the aggregate follows the closed form for the views that see each point. The largest departure comes from image gradients measured per pixel, and a per-pixel correction removes it. Finally, the finite-view estimate is unbiased, so networks supervised by such aggregates can be trained on noisy targets from a few views. We train point-cloud networks on targets from four random views per shape and draw new views in every epoch. Their rank correlation with the all-view target is at most 0.04 lower than that of networks trained on all 256 views.
