---
title: "SpectralGS: Spectral Gaussian Splatting for Unsupervised Spectral Super-Resolution"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 69
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29388"
tags: ["SpectralGS", "高光谱超分", "高斯泼溅"]
---

# SpectralGS: Spectral Gaussian Splatting for Unsupervised Spectral Super-Resolution

提出光谱高斯泼溅框架SpectralGS，用共享光谱高斯原语与光谱响应投影渲染实现无监督光谱超分辨率。

[阅读原文](https://arxiv.org/abs/2611.29388)

## 内容

arXiv:2611.29388v1 Announce Type: new
Abstract: Unsupervised spectral super-resolution aims to recover spectral information from RGB images without paired hyperspectral data. However, the limited spectral information in RGB observations makes learning an effective spatial-spectral representation challenging, requiring the incorporation of structured spectral modeling with sensor imaging. In this paper, we propose SpectralGS, a spectral Gaussian splatting framework comprising two components: Shared Spectral Gaussian Representation and Spectral Response Projection Rendering. The representation module constructs a continuous spatial-spectral representation via shared spectral and local spatial Gaussian primitives, exploiting the low-rank spectral structure of hyperspectral images. The rendering module utilizes the spectral response function (SRF) to apply integral projection to the continuous representation, blending it to generate an RGB image. Consistency between the rendered and observed RGB images provides training supervision. Our main contribution is a Gaussian splatting framework that integrates structured continuous spatial-spectral representation with imaging response-based rendering, enabling unsupervised spectral reconstruction. Extensive experiments demonstrate that our method outperforms current state-of-the-art methods.
