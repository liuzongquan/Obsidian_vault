---
title: "ORSIFlow: Saliency-Guided Rectified Flow for Optical Remote Sensing Salient Object Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.28584"
tags: ["ORSIFlow", "整流流", "遥感显著性"]
---

# ORSIFlow: Saliency-Guided Rectified Flow for Optical Remote Sensing Salient Object Detection

提出显著性引导的整流流框架ORSIFlow，在冻结VAE潜空间少步生成遥感显著目标图，兼顾效率与精度。

[阅读原文](https://arxiv.org/abs/2603.28584)

## 内容

arXiv:2603.28584v5 Announce Type: replace
Abstract: Optical Remote Sensing Image Salient Object Detection (ORSI-SOD) remains challenging due to complex backgrounds, low contrast, irregular object shapes, and large variations in object scale. Existing discriminative methods directly regress saliency maps, while recent diffusion-based generative approaches suffer from stochastic sampling and high computational cost. In this paper, we propose ORSIFlow, a saliency-guided rectified flow framework that reformulates ORSI-SOD as a deterministic latent flow generation problem. ORSIFlow performs saliency mask generation in a compact latent space constructed by a frozen variational autoencoder, enabling efficient inference with only a few steps. To enhance saliency awareness, we design a Salient Feature Discriminator for global semantic discrimination and a Salient Feature Calibrator for precise boundary refinement. Extensive experiments on multiple public benchmarks show that ORSIFlow achieves state-of-the-art performance with significantly improved efficiency.
