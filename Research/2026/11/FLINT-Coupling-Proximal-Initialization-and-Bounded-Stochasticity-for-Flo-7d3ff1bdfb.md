---
title: "FLINT: Coupling Proximal Initialization and Bounded Stochasticity for Flow-Matching Inverse Problems"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.05945"
tags: ["FLINT", "流匹配", "逆问题"]
---

# FLINT: Coupling Proximal Initialization and Bounded Stochasticity for Flow-Matching Inverse Problems

提出FLINT两阶段流匹配逆问题求解，耦合近端初始化与有界随机性提升感知质量。

[阅读原文](https://arxiv.org/abs/2611.05945)

## 内容

arXiv:2611.05945v1 Announce Type: new
Abstract: Flow matching models have emerged as a dominant paradigm for generative posterior sampling in imaging inverse problems. Existing solvers follow two distinct lines of work: trajectory-space methods, which refine sampling dynamics from random initial noise, and source-space methods, which optimize the initial noise itself. While most prior work treats these as independent design choices, we show that they are inherently coupled. We derive a unified stability bound that links initialization proximity and cumulative sampling stochasticity through a multiplicative envelope, complemented by two empirical observations. First, we identify a sufficiency regime in which a moderately optimized proximal source initialization is enough to attain the performance plateau, rendering exhaustive source-space optimization unnecessary. Second, this initial advantage is fragile: it is eroded by excessive stochasticity accumulation during guided sampling, necessitating a mechanism that bounds the cumulative noise injection. These findings motivate FLINT, a two-stage framework that operationalizes this coupling. FLINT establishes a high-fidelity starting point via a manifold-constrained proximal objective in only a few iterations, then performs guided sampling under a bounded stochasticity schedule that helps prevent erasure of the initialization advantage. Across diverse inverse problems, FLINT delivers state of the art perceptual quality and competitive distortion metrics while maintaining superior computational efficiency.
