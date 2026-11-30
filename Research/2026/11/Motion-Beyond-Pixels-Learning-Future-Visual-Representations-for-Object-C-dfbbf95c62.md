---
title: "Motion Beyond Pixels: Learning Future Visual Representations for Object-Centric Dynamics"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34644"
tags: ["MotionRep", "DINO表征", "物体流"]
---

# Motion Beyond Pixels: Learning Future Visual Representations for Object-Centric Dynamics

提出联合生成未来DINO表征与3D物体流的MotionRep，并用DINO-VAE压缩特征，在仿真与真实操作基准上优于像素基线且仅需三步去噪。

[阅读原文](https://arxiv.org/abs/2611.34644)

## 内容

arXiv:2611.34644v2 Announce Type: replace-cross
Abstract: Many embodied world models predict future states in latent spaces optimized for RGB reconstruction, which do not explicitly prioritize object-level semantics and geometry relevant to motion generation. We present MotionRep, a visual representation world model that jointly generates future DINO representations and 3D object flow, coupling semantic and geometric information with object-centric dynamics. To make high-dimensional DINO features amenable to generative modeling, we introduce DINO-VAE, which combines temporal and channel compression with latent regularization to produce compact latents while preserving semantic and geometric information. Conditioned on an initial observation, object query points, and a language instruction, a unified diffusion transformer predicts future visual representations and 3D object flow through joint attention. MotionRep employs asymmetric modality-specific noise schedules to keep the visual stream ahead of 3D object flow during joint denoising, allowing progressively refined future visual representations to guide flow generation. Experiments on simulated and real-world manipulation benchmarks demonstrate that MotionRep outperforms pixel-based baselines in 3D object flow accuracy and generalization to unseen scenes, while requiring only three denoising steps for inference. These results support predictive visual representations as an effective future-state space for object-centric dynamics modeling.
