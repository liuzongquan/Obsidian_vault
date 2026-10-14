---
title: "PLEDGE: Progressive Lossy Error-Bounded Compression of 3D Gaussian Splatting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17605"
tags: ["PLEDGE", "3DGS压缩", "误差有界"]
---

# PLEDGE: Progressive Lossy Error-Bounded Compression of 3D Gaussian Splatting

提出PLEDGE免训练渐进误差有界3DGS编解码器，将四类用户容差转为逐图元量化界。

[阅读原文](https://arxiv.org/abs/2610.17605)

## 内容

arXiv:2610.17605v1 Announce Type: new
Abstract: Existing 3D Gaussian Splatting (3DGS) codecs report reconstruction quality after compression, and give users little control over the distortion of individual primitives. We present PLEDGE, a training-free, progressive, error-bounded codec that translates four user-declared tolerances into per-primitive quantization bounds: screen-space position, footprint deformation due to rotation and scale, view-dependent color, and opacity. The bounds apply throughout a declared camera domain, including previously unseen viewpoints. Position and opacity are bounded directly; footprint deformation is bounded under the rasterizer's affine projection model, and color is bounded over all viewing directions. PLEDGE organizes quantized residuals into a progressive bitstream with explicit error bounds for every valid prefix. Experiments across thirteen scenes verify all declared per-mechanism bounds and demonstrate competitive rate-distortion performance. The four tolerances incur substantially different rate costs, so users can spend rate where their application needs it.
