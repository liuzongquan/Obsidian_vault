---
title: "From the Superderivative to a Relative-Gradient Edge Operator"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 66
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.38530"
tags: ["对数梯度", "边缘检测", "超导数"]
---

# From the Superderivative to a Relative-Gradient Edge Operator

从超导数出发构造相对梯度边缘算子，对全局亮度缩放不变，并在BSDS500上与经典算子比较。

[阅读原文](https://arxiv.org/abs/2610.38530)

## 内容

arXiv:2610.38530v1 Announce Type: cross
Abstract: First-derivative edge detectors such as Sobel, Prewitt, Roberts and Scharr measure absolute grey-level differences. We revisit the log-gradient magnitude, a relative-gradient edge operator, and motivate it by analogy with the superderivative, a multiplicative derivative in which the independent variable is perturbed multiplicatively rather than additively. In one and two dimensions the logarithm of the superderivative is a radial logarithmic derivative; its local, origin-free, isotropic analogue is the magnitude of the logarithmic gradient. The resulting operator measures relative rather than absolute change, giving an edge-strength map that is invariant under global intensity rescaling. We present the theory, show how the operator can be implemented in two steps---a classical gradient kernel plus a pointwise division---and compare it with standard first-derivative filters on synthetic images with ground-truth edges and on the official BSDS500 benchmark. We also study a parametric family that interpolates between the absolute gradient and the log-gradient; empirically, the best members are small intermediate exponents, which edge the classical kernels by a small but statistically detectable margin in the per-image metric and, with the same Gaussian smoothing as the single-$\sigma$ Canny, match it in ODS and lead it in OIS and AP, while the tuned Canny remains ahead in ODS. The single-threshold margin over the kernels does not replicate on the held-out test split, and the fully relative endpoint is never the best member, its ranking depending on the edge-map normalisation. The contribution is the construction and the invariance it buys, not a new state of the art.
