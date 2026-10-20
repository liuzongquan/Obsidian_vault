---
title: "PRISM: Feed-Forward Single-Image 3D Reconstruction via Geometric Warp-Residual Modeling"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.25430"
tags: ["PRISM", "单图3D重建", "几何warp"]
---

# PRISM: Feed-Forward Single-Image 3D Reconstruction via Geometric Warp-Residual Modeling

提出PRISM，将多视角潜变量预测分解为几何前向warp先验与学习残差修正，无需扩散采样，单场景重建仅需36秒。

[阅读原文](https://arxiv.org/abs/2606.25430)

## 内容

arXiv:2606.25430v2 Announce Type: replace
Abstract: Reconstructing 3D scenes from a single image is a fundamental challenge in computer vision, with broad applications in virtual reality, robotics, and content creation. Recent methods achieve outstanding performance by leveraging camera-controlled video diffusion models, but rely on iterative diffusion sampling, which greatly limits their practical deployment. We observe that geometric forward warping alone can cover the majority of a target view directly from the input image, with only a compact residual left for the encoder to correct. Motivated by this observation, we propose PRISM, a feed-forward framework that decomposes multi-view latent prediction into a parameter-free geometric prior and a learned residual correction, with no diffusion sampling required at inference. To enable generalization from purely synthetic training data, we devise a two-stage training strategy combining latents supervised distillation for geometric generalization and perceptual fine-tuning for appearance quality optimization. Extensive experiments on three benchmarks demonstrate that PRISM achieves competitive reconstruction quality compared with diffusion-based methods, while reducing inference time dramatically to only 36 seconds per scene. Our code is available at \url{https://github.com/microjie372/PRISM}.
