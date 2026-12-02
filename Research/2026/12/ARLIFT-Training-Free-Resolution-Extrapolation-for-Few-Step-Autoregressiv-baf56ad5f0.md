---
title: "ARLIFT: Training-Free Resolution Extrapolation for Few-Step Autoregressive Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01190"
tags: ["ARLIFT", "视频生成", "分辨率外推"]
---

# ARLIFT: Training-Free Resolution Extrapolation for Few-Step Autoregressive Video Generation

提出免训练框架ARLIFT，用低分辨率分支潜变量引导高分辨率分支，将少步自回归视频生成分辨率翻倍并提升成像质量。

[阅读原文](https://arxiv.org/abs/2612.01190)

## 内容

arXiv:2612.01190v1 Announce Type: new
Abstract: Extending few-step autoregressive video models beyond their native resolution is challenging: denoising offers few opportunities to correct structural errors before they propagate through the generation history. We present ARLIFT, a training-free framework that couples low- and high-resolution generation using the same frozen backbone. The low-resolution branch first completes the video; its final block latents are spatially upsampled into fixed references for corresponding high-resolution blocks. Gaussian-filtered reference residuals guide coarse structure while preserving the high-resolution prediction's contribution to fine detail. Guidance decays across prediction stages and is disabled in the final stages. We adopt compact MemRoPE histories independently in both branches to support temporal continuity. On Krea Realtime 14B and LongLive 2.0 5B, ARLIFT doubles the native width and height and improves VBench imaging quality over interpolation and the compared resolution-extrapolation baselines. Temporal results vary by backbone; LongLive ablations show improved subject consistency, background consistency, and motion smoothness with compact history.
