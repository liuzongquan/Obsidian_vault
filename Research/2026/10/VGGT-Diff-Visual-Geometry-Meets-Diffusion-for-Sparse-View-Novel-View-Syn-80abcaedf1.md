---
title: "VGGT-Diff: Visual Geometry Meets Diffusion for Sparse-View Novel View Synthesis"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.33253"
tags: ["VGGT-Diff", "稀疏视角合成", "扩散模型"]
---

# VGGT-Diff: Visual Geometry Meets Diffusion for Sparse-View Novel View Synthesis

论文提出VGGT-Diff，将VGGT视觉几何潜变量路由到预训练视频扩散模型，提升稀疏视角新视图合成的插值与外推质量。

[阅读原文](https://arxiv.org/abs/2609.33253)

## 内容

arXiv:2609.33253v2 Announce Type: replace
Abstract: We present VGGT-Diff, a geometry-routed multi-view diffusion model for sparse-view novel view synthesis. Existing novel view synthesis (NVS) methods face a fundamental trade-off: reconstruction-based approaches preserve observed geometry but struggle to synthesize unseen regions, while diffusion-based methods provide strong generative priors yet rely on implicit source-to-query correspondence. VGGT-Diff bridges these regimes by routing visual geometry latents from VGGT-{\Omega} into a pretrained video diffusion model. Each visual token is associated with a 3D point and confidence, then transformed into query-aligned latent conditions through a confidence-aware Visual Geometry Router (VGR) that preserves front and back surface evidence. These conditions guide joint target-view denoising, while Point-Track Residual Consistency (PTRC) regularizes predicted-clean residuals along reliable 3D tracks, improving multi-view stability. We further introduce robust geometry conditioning, combining training-time regularization with inference-time guidance for improved robustness. Experiments show competitive or state-of-the-art performance across interpolation and extrapolation under different viewpoint difficulties. Our code is available at https://github.com/chenkangjie1123/VGGT-Diff.
