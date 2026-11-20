---
title: "UHD Low-Light Image Enhancement via Real-Time Enhancement Methods with Clifford Information Fusion"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.09321"
tags: ["UHD低光增强", "Clifford代数", "实时推理"]
---

# UHD Low-Light Image Enhancement via Real-Time Enhancement Methods with Clifford Information Fusion

提出基于Clifford代数几何特征融合的实时UHD低光增强网络，单消费级设备上实现4K/8K毫秒级推理。

[阅读原文](https://arxiv.org/abs/2604.09321)

## 内容

arXiv:2604.09321v2 Announce Type: replace-cross
Abstract: Considering efficiency, ultra-high-definition (UHD) low-light image restoration is extremely challenging. Existing methods based on Transformer architectures or high-dimensional complex convolutional neural networks often suffer from the "memory wall" bottleneck, failing to achieve millisecond-level inference on edge devices. To address this issue, we propose a novel real-time UHD low-light enhancement network based on geometric feature fusion using Clifford algebra in 2D Euclidean space. First, we construct a four-layer feature pyramid with gradually increasing resolution, which decomposes input images into low-frequency and high-frequency structural components via a Gaussian blur kernel, and adopts a lightweight U-Net based on depthwise separable convolution for dual-branch feature extraction. Second, to resolve structural information loss and artifacts from traditional high-low frequency feature fusion, we introduce spatially aware Clifford algebra, which maps feature tensors to a multivector space (scalars, vectors, bivectors) and uses Clifford similarity to aggregate features while suppressing noise and preserving textures. In the reconstruction stage, the network outputs adaptive Gamma and Gain maps, which perform physically constrained non-linear brightness adjustment via Retinex theory. Integrated with FP16 mixed-precision computation and dynamic operator fusion, our method achieves millisecond-level inference for 4K/8K images on a single consumer-grade device, while outperforming state-of-the-art (SOTA) models on several restoration metrics.
