---
title: "End-to-End Differentiable Diffusion Conditioning for Physics-Informed Optimization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31721"
tags: ["D2C", "扩散模型", "离线优化"]
---

# End-to-End Differentiable Diffusion Conditioning for Physics-Informed Optimization

提出可微扩散条件化，将冻结扩散模型变为端到端梯度优化器，在激光脉冲与数据中心调度任务上最优。

[阅读原文](https://arxiv.org/abs/2610.31721)

## 内容

arXiv:2610.31721v1 Announce Type: cross
Abstract: Optimizing high-dimensional physical systems under expensive evaluations and complex constraints is a central challenge in science and engineering. In offline model-based optimization (MBO), methods must improve designs using only a fixed dataset and no test-time access to the true objective. However, existing methods typically suffer from conservatism, unconstrained surrogate exploitation, or function as static inference-time samplers that cannot refine candidates against precise physical objectives. In this paper, we propose Differentiable Diffusion Conditioning (D2C) for offline MBO, which leverages the fact that deterministic sampling makes the reverse denoising chain differentiable with respect to the conditioning signal. D2C turns a frozen conditional diffusion model into an end-to-end gradient-based optimizer by directly optimizing conditioning variables at test time via gradients from frozen surrogate objectives and physics-informed penalties backpropagated through the reverse chain. We implement this idea in a composed proposer-evaluator framework and evaluate it on laser pulse optimization for inertial confinement fusion, sustainable data-center workload scheduling, and four Design-Bench tasks. Our method achieves the strongest results on the two real-world tasks and the best average rank across four Design-Bench tasks.
