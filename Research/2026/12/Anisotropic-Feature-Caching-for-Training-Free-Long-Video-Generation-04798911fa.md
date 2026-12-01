---
title: "Anisotropic Feature Caching for Training-Free Long Video Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38065"
tags: ["AlignSpan", "长视频生成", "免训练缓存"]
---

# Anisotropic Feature Caching for Training-Free Long Video Generation

AlignSpan按融合权重分配复用阈值并在线校准误差，免训练加速三种视频生成模型2.13到2.58倍且PSNR更高。

[阅读原文](https://arxiv.org/abs/2611.38065)

## 内容

arXiv:2611.38065v1 Announce Type: cross
Abstract: Training-free long video generation commonly extends a short-clip diffusion transformer with dual-path sampling: at every denoising step a local path denoises overlapping temporal windows, a global path denoises temporally dilated clips, and the two predictions are fused. A 21 s video then needs 11 to 14 backbone evaluations per step and several GPU-hours in total. Existing feature caches treat all of these evaluations alike, although their errors do not affect the output equally: the fusion weight scales the error of each path and drives the global contribution toward zero late in sampling, and only a non-overlapping subset of the local windows covers the sequence, while the remaining windows smooth the transitions between them. We present AlignSpan, a training-free cache scheduler that gives each path a reuse threshold inversely proportional to its fusion weight, reuses seam-refinement windows under a latent seam check, and prices every cache hit with an online-calibrated error model. On 40 VBench-Long prompts (21-23 s videos), AlignSpan accelerates MiniMax-H3, HunyuanVideo, and Wan2.1-1.3B by 2.27x, 2.58x, and 2.13x, and on all three it is both faster than per-unit EasyCache and closer to the unaccelerated output (+0.5 to +2.8 dB PSNR); a HunyuanVideo sample drops from 2.9 h to 1.1 h.
