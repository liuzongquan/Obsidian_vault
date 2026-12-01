---
title: "UniHDR: Universal HDR Reconstruction from a Single Image"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40149"
tags: ["UniHDR", "单图HDR", "全景重建"]
---

# UniHDR: Universal HDR Reconstruction from a Single Image

提出UniHDR，用噪声自适应锚定微调扩散Transformer，从单张8位图重建HDR并支持全景。

[阅读原文](https://arxiv.org/abs/2611.40149)

## 内容

arXiv:2611.40149v1 Announce Type: new
Abstract: Single-image HDR reconstruction recovers linear radiance from an 8-bit image whose brightest content is clipped. Diffusion methods sample a new image conditioned on the input, although every unclipped pixel already measures the scene. We present UniHDR, which anchors the reconstruction to what the camera captured and generates what it clipped. We fine-tune a pretrained diffusion transformer and sample under noise-adaptive anchoring: the unclipped region is reset to the linearised input latent at every step but the last $K$, and $K$ is set by the input's sensor noise. Without an assumed curve or a separate estimator, we extract the inverse camera response curve from two unanchored steps of the generator to linearise the anchor. One model serves perspective images and 360-degree panoramas at input resolution. UniHDR outperforms prior methods in highlight recovery on perspective images, in scene lighting on panoramas scored by path-traced spheres, and in response estimation on camera and film curves. Code and models are publicly available at https://github.com/xpchu/UniHDR.
