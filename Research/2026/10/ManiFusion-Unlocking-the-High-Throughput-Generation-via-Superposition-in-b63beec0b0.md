---
title: "ManiFusion: Unlocking the High-Throughput Generation via Superposition in Manifold Space"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21433"
tags: ["ManiFusion", "扩散模型", "多样本融合"]
---

# ManiFusion: Unlocking the High-Throughput Generation via Superposition in Manifold Space

论文提出ManiFusion，在流形空间融合多样本扩散计算，提升生成吞吐且质量损失极小。

[阅读原文](https://arxiv.org/abs/2610.21433)

## 内容

arXiv:2610.21433v1 Announce Type: new
Abstract: Diffusion models achieve high-quality image generation but remain computationally expensive due to iterative denoising across many timesteps. Existing acceleration methods mainly reduce per-sample latency, but gains along this axis are becoming saturated. We instead explore an orthogonal throughput-oriented direction by processing multiple samples within a single denoising evaluation. To this end, we propose ManiFusion, a backbone-agnostic framework for multi-sample generation through fused-space computation. ManiFusion jointly processes multiple samples by fusing them before the denoising backbone and separating them afterward through unfusion. We provide a geometric perspective on how multiple samples can share a fused representation while retaining the information needed to guide their individual generation trajectories. To better align fusion allocation with denoising stages, ManiFusion uses Trajectory-Fusion Scheduling (TFS), which dynamically adjusts fusion factors throughout sampling. ManiFusion generalizes across diffusion families, including both U-Net and transformer backbones in pixel and latent spaces. We further show that ManiFusion composes with existing acceleration methods and reaches throughput regimes unattainable by prior approaches with minimal quality degradation.
