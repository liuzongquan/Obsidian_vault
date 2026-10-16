---
title: "Rethinking Classifier-Free Guidance for TI2I Flow Matching"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21550"
tags: ["TI2I", "无分类器引导", "图像编辑"]
---

# Rethinking Classifier-Free Guidance for TI2I Flow Matching

论文分析TI2I流匹配中CFG在噪声阶段有害，提出早期校正以改善编辑可控性。

[阅读原文](https://arxiv.org/abs/2610.21550)

## 内容

arXiv:2610.21550v1 Announce Type: new
Abstract: We study Text-and-Image-to-Image (TI2I) flow matching methods for controllable image editing. In a broader generative modeling context, Classifier-Free Guidance (CFG) is established as a key component responsible for high quality outputs. However, we argue that its role in TI2I modeling is poorly understood. Specifically, we make the surprising observation that the CFG mechanism is implicitly harmful for editing in the noisy phase of flow modeling, hindering instruction following and controllability. We propose a simple correction in the early flow steps, enabling a richer alignment-preservation tradeoff at no extra cost. The effectiveness of our approach is demonstrated on both pixel-space and latent TI2I flows.
