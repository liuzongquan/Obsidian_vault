---
title: "NullFlow: One-Step Generative Reconstruction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.22696"
tags: ["NullFlow", "单步重建", "生成逆问题"]
---

# NullFlow: One-Step Generative Reconstruction

提出NullFlow将生成流约束于测量一致子空间，单次网络评估完成图像重建。

[阅读原文](https://arxiv.org/abs/2606.22696)

## 内容

arXiv:2606.22696v2 Announce Type: replace
Abstract: We propose NullFlow, a principled framework for one-step generative image reconstruction. Our key idea is to confine the generative flow to a measurement-consistent subspace. Because the flow never leaves this subspace, NullFlow needs no separate data-fidelity corrections, unlike existing solvers. NullFlow samples in a single network evaluation by learning the flow's average velocity, avoiding the step-by-step integration of the traditional flow matching methods. We prove that the average velocity of this constrained flow provides a consistent training objective for learning a one-step posterior sampler. We empirically demonstrate on image inpainting and accelerated MRI that NullFlow matches state-of-the-art diffusion solvers while cutting inference from hundreds of network evaluations to one. Code is available at https://github.com/uw-cig/NullFlow.
