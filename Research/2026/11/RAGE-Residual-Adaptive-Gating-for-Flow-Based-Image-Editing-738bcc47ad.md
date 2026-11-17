---
title: "RAGE: Residual-Adaptive Gating for Flow-Based Image Editing"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21177"
tags: ["RAGE", "图像编辑", "FlowEdit"]
---

# RAGE: Residual-Adaptive Gating for Flow-Based Image Editing

将源保真控制建模为随机最优控制，导出残差门控原则，无需掩码或重训练即改善SD3与FLUX背景保持。

[阅读原文](https://arxiv.org/abs/2611.21177)

## 内容

arXiv:2611.21177v1 Announce Type: new
Abstract: Recent inversion-free, flow-based image editing methods evolve the source image toward the target via a differential velocity field. We observe that this velocity field does not explicitly account for which regions should be preserved, leading to unintended drift in non-editing regions. To address this, we formulate source fidelity control as a stochastic optimal control problem in which a selective fidelity term on the editing residual is enforced along the editing trajectory. Solving this problem and approximating its solution yields the Residual Gating Principle: each latent component is pulled back toward the source with a gain that decays exponentially with the local residual magnitude, so that small deviations are suppressed while large, semantically meaningful edits pass through unimpeded. The proposed method, RAGE, requires only one lightweight gated interpolation per sampling step, involves no mask estimation, attention maps, retraining, or architecture-specific modifications, and is applied on top of FlowEdit-based editors. On PIE-Bench, RAGE achieves the best overall rank among 17 methods and substantially improves background preservation on both Stable Diffusion 3 and FLUX backbones while maintaining competitive editing quality.
