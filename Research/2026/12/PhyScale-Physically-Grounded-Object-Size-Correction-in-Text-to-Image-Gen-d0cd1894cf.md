---
title: "PhyScale: Physically Grounded Object Size Correction in Text-to-Image Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38935"
tags: ["PhyScale", "物体尺寸", "文生图"]
---

# PhyScale: Physically Grounded Object Size Correction in Text-to-Image Generation

把图像物体尺寸纠错建模为几何推断与规划，仅用2,468对渲染数据适配编辑器，效果相当且推理成本仅二十分之一。

[阅读原文](https://arxiv.org/abs/2611.38935)

## 内容

arXiv:2611.38935v1 Announce Type: new
Abstract: Generated images can appear photorealistic while depicting objects at implausible relative physical sizes. Correcting these errors requires distinguishing physical size from its depth- and pose-dependent appearance. We introduce PhyScale, a framework that formulates size correction as geometric inference and planning, separating physical-size changes from their image-space realization. Using typical real-world object dimensions from a knowledge base and estimated scene geometry, it computes size, depth, and placement commands for an image editor controlled through spatial rotary positional embeddings. To learn the associated appearance changes, we adapt the editor on only 2,468 paired renders from controlled 3D object transformations. The resulting editor outperforms prior geometry-aware editors in target fidelity and identity preservation on real-image edits. Combined with our geometric inference and planning front end, it matches a state-of-the-art VLM-based correction pipeline on GenScale at one-twentieth of the inference cost, and human raters prefer its corrections.
