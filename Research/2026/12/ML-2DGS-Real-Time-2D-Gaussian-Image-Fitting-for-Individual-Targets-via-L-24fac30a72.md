---
title: "ML-2DGS: Real-Time 2D Gaussian Image Fitting for Individual Targets via Learned Gradient Dynamics"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05695"
tags: ["ML-2DGS", "高斯泼溅", "实时拟合"]
---

# ML-2DGS: Real-Time 2D Gaussian Image Fitting for Individual Targets via Learned Gradient Dynamics

提出学习型优化器ML-2DGS，两次rollout实时拟合2D高斯图像，PSNR优于AdamW。

[阅读原文](https://arxiv.org/abs/2612.05695)

## 内容

arXiv:2612.05695v1 Announce Type: new
Abstract: Two-dimensional Gaussian splatting provides an explicit image representation that renders efficiently, but fitting a previously unseen image still requires costly optimization for that target. We present ML-2DGS, a learned optimizer that retains feedback from differentiable rendering while replacing long generic optimization trajectories with a short sequence of rollouts conditioned on gradients. Starting from deterministic content-aware initialization, each rollout renders the current Gaussian state, differentiates its reconstruction loss, and applies a shared transition to the position, anisotropic scale, rotation, and color of every primitive. A compact model with two rollouts initializes, fits, and renders 30k Gaussians at 512x512 in 13.94 ms (71.72 FPS); the same checkpoint processes 105k Gaussians at 1280x720 in 22.55 ms (44.34 FPS). Under matched initialization, rendering, gradient computation, state constraints, and budget, the learned transition improves PSNR over AdamW by 1.23 dB after two gradient evaluations and by 2.76 dB after eight. A separately trained variable horizon model extends the quality versus latency range and reaches 42.93 dB in 0.895 s under a fixed cap of 50 rollouts with incumbent selection based on the objective. These results demonstrate real-time construction, rather than only real-time rendering, of Gaussian image representations for individual targets.
