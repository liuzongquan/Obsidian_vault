---
title: "Data-Driven Imaging as Fixed-Point Feasibility Problem: A Unified Projected Landweber Method with Convergence Guarantees"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 65
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00861"
tags: ["Landweber", "逆问题", "不动点"]
---

# Data-Driven Imaging as Fixed-Point Feasibility Problem: A Unified Projected Landweber Method with Convergence Guarantees

把数据驱动成像表述为不动点可行性问题，提出带收敛保证的自适应投影Landweber方法统一处理高斯与非高斯噪声。

[阅读原文](https://arxiv.org/abs/2612.00861)

## 内容

arXiv:2612.00861v1 Announce Type: new
Abstract: Learning-based approaches, such as Plug-and-Play (PnP) denoising prior and Regularization by denoising (RED) combined with first-order optimization algorithms, can effectively solve imaging inverse problems. However, such approaches are typically tied to a single noise model, and RED imposes assumptions on the denoiser that trained networks rarely satisfy, so a unified treatment of Gaussian and non-Gaussian inverse problems is still missing. The strict pseudo-contractive (SPC) denoisers recently developed for this purpose turn a learned prior into a fixed-point set. The Gaussian, Poisson, and salt-and-pepper noise models are each cast as a closed convex set of admissible measurements with an explicit Euclidean projection. Together with the fixed-point prior, this forms exactly the structure of a classical fixed-point feasibility problem, whose operator theory is well developed yet has remained largely separate from data-driven imaging. This identity places data-driven imaging inside that framework, and we develop a unified adaptive Projected Landweber Method (PLM) with convergence guarantees for imaging inverse problems under Gaussian and non-Gaussian noise. Numerical experiments on imaging inverse problems with Gaussian, Poisson, and salt-and-pepper noise verify the effectiveness of PLM.
