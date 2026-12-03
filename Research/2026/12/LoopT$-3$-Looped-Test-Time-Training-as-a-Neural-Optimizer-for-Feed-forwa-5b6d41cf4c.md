---
title: "LoopT$^3$: Looped Test-Time Training as a Neural Optimizer for Feed-forward 3DGS Reconstruction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03196"
tags: ["LoopT^3", "3DGS", "测试时训练"]
---

# LoopT$^3$: Looped Test-Time Training as a Neural Optimizer for Feed-forward 3DGS Reconstruction

提出循环测试时训练的线性时间前馈3DGS方法，迭代优化高斯并提升PSNR。

[阅读原文](https://arxiv.org/abs/2612.03196)

## 内容

arXiv:2612.03196v1 Announce Type: cross
Abstract: Feed-forward 3D Gaussian Splatting (3DGS) methods reconstruct scenes within seconds, but they predict the Gaussians in a single pass without feedback. As a result, they fall behind optimization-based methods in reconstruction quality with long input sequences. To this end, we propose LoopT$^3$, a linear-time feed-forward 3DGS method that uses a looped test-time training (TTT) network as a neural optimizer to refine the Gaussians iteratively. In each loop, it feeds the residuals between its renderings and the input views back into the same network to correct the Gaussians. To improve the quality at extrapolated views, LoopT$^3$ uses a unified optimization framework that treats views imagined by a video diffusion model as additional constraints and cross-checks them against the captured views. On DL3DV-140 and Tanks&Temples with 16 to 64 input views, LoopT$^3$ achieves the highest PSNR among all compared methods and outperforms the previous state-of-the-art linear-time method by up to 1.25 dB. To the best of our knowledge, it is the first linear-time feed-forward 3DGS method that surpasses optimization-based methods in PSNR with 64 input views, while running over 30$\times$ faster. Adding the imagined views further improves PSNR at extrapolated views by up to 0.8 dB, and the final renderings even surpass the images produced by the diffusion model alone.
