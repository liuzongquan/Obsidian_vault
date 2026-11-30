---
title: "Every Model Has Its Moment: Multi-Diffusion Hypothesis Sharing for Real-World Image Super-Resolution"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37728"
tags: ["SyncShare", "图像超分", "多扩散共享"]
---

# Every Model Has Its Moment: Multi-Diffusion Hypothesis Sharing for Real-World Image Super-Resolution

提出SyncShare免训练多扩散假设共享方法，在采样过程中注入优胜假设提升真实图像超分。

[阅读原文](https://arxiv.org/abs/2611.37728)

## 内容

arXiv:2611.37728v1 Announce Type: new
Abstract: Real-world image super-resolution (Real-ISR) systems commit to one diffusion restorer, though available restorers bring distinct priors and fail on different inputs. We inspect sampling trajectories: under a shared LQ-relative score, DiffBIR, SeeSR, DiT4SR, and DP2O-FLUX trade the lead as denoising proceeds, changing leader at least once on 16 of 20 sampled RealSR\_512 images, so the best estimate is a moving target, not a fixed model. However, combining them so their strengths offset is difficult: their latent parameterizations, schedules, and state-transition rules preclude direct state exchange, so prior systems compare final outputs or chain restorers. Capturing it requires progress-aligned comparison and injection that leaves each recipient's native dynamics intact. SyncShare meets both without training. Branches pause on a normalized-progress grid, ranking RGB hypotheses by relative gain over bicubic LR across four no-reference metrics. A loser receives only the displacement to the winner in its own encoder space, so agreement transfers nothing, and its native sampler resumes. Each branch keeps its own continuation beside at most one injected alternative, so the pool cannot converge onto one trajectory. On four real-world benchmarks, SyncShare leads on CLIPIQA+, MUSIQ, MANIQA, and held-out TOPIQ-NR, lifting DP2O-FLUX on RealLR200 from 0.7334/0.5824 to 0.7738/0.6269 in CLIPIQA+/MANIQA. Ablations place the gain in the protocol, not in pooling: dual-path relative injection outperforms final-stage sharing. Needing neither retraining nor a shared latent space, it extends to newly released restorers, turning a frozen pool into one stronger model.
