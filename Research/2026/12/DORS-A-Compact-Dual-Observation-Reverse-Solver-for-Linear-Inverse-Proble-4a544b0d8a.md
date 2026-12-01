---
title: "DORS: A Compact Dual-Observation Reverse Solver for Linear Inverse Problems"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38353"
tags: ["DORS", "线性逆问题", "扩散求解器"]
---

# DORS: A Compact Dual-Observation Reverse Solver for Linear Inverse Problems

提出双观测确定性求解器DORS，精化器仅3.7M参数且可跨测量算子复用，去模糊与MRI均提升。

[阅读原文](https://arxiv.org/abs/2611.38353)

## 内容

arXiv:2611.38353v1 Announce Type: new
Abstract: Conditional diffusion methods for linear inverse problems learn a reverse estimator predicting the clean image from a diffusion latent and a physical measurement. We present DORS, a compact dual-observation deterministic solver for linear inverse problems whose learned refiner can be reused across measurement operators. Derived from a residual diffusion path, DORS alternates analytic dual-observation fusion with a shared 3.7M-parameter refiner trained from scratch through the complete reconstruction chain. The forward process specifies the latent's observation model, so at every step the clean image is observed twice, through the current latent and original measurement, and both likelihoods are Gaussian with known parameters. The refiner receives only the fused estimate and a scalar proximal coefficient, while the measurement model enters through initialization and fusion. We show the latent quadratic is centered at a schedule-weighted average of earlier reconstructions, the trajectory center, whose influence the measurement operator attenuates in well-observed directions. With matched backbone and training budgets, DORS improves over latent-conditioned refinement on motion deblurring and single-coil MRI. Task-specific models outperform the compared methods on deblurring, inpainting, super-resolution, and MRI, with the fewest parameters and lowest measured peak memory in the deblurring comparison. With refiner weights fixed, a deblurring model transfers to super-resolution and a single-coil MRI model to multi-coil reconstruction, the latter with one calibrated fusion scalar. Code will be released.
