---
title: "Real-Time Volumetric Light Transport Inference without a Path"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.12103"
tags: ["体积光传输", "神经渲染", "实时"]
---

# Real-Time Volumetric Light Transport Inference without a Path

提出从廉价主光线与环境采样特征直接推断体积光传输的实时方法，无需路径追踪辐射估计。

[阅读原文](https://arxiv.org/abs/2611.12103)

## 内容

arXiv:2611.12103v1 Announce Type: cross
Abstract: We present a real-time method for reconstructing fully integrated pixel radiance in rendered volumetric media under direct and ambient environmental illumination, using compact, low-cost scene features and statistics. Unlike Monte Carlo denoising pipelines for volumetric rendering, which depend on computationally expensive path-traced radiance estimates, our approach directly infers the final light-transport solution from inexpensive primary-ray and environment sample evaluations. We show that these features form a near-sufficient representation of the scene, enabling accurate reconstruction at substantially lower computational cost. Using an attention-augmented image-to-image network, we demonstrate that complete pixel radiance can be inferred directly from these auxiliary features, without requiring the original radiance signal. Operating in image space also provides a more stable computational cost as the camera zooms into or out of the volume, with substantially less dependence on volume density than approaches based on explicit multiple-scattering simulation. We demonstrate real-time performance and high reconstruction accuracy in challenging volumetric cloud scenarios.
