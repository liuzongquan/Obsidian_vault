---
title: "GauBlend: Dynamic Gaussian Blending Bases via One-Step Diffusion for One-Shot Animatable Head Avatars"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38753"
tags: ["GauBlend", "头部化身", "单步扩散"]
---

# GauBlend: Dynamic Gaussian Blending Bases via One-Step Diffusion for One-Shot Animatable Head Avatars

用单步扩散生成带动态外观混合基的规范高斯头像，单图重建可动头部并支持114 FPS动画。

[阅读原文](https://arxiv.org/abs/2611.38753)

## 内容

arXiv:2611.38753v1 Announce Type: new
Abstract: One-shot animatable head avatar reconstruction aims to reconstruct a 3D head from a single image and animate it under novel motions. Although recent feed-forward methods have advanced the field with large regression-based transformers, it remains challenging to efficiently model detailed, expression-dependent appearance from a single input image. Consequently, they often produce avatars with stiff expressions and slow animation. In this work, we propose GauBlend, a one-step diffusion model that generates a canonical Gaussian avatar with a dynamic appearance blending basis, enabling efficient dynamic appearance modeling during animation. To address the ill-posed nature of one-shot reconstruction, we integrate a 3D canonical avatar representation into a 2D diffusion pipeline, directly generating, animating, and rendering it at each timestep during training. This enables effective 2D supervision while preserving 3D consistency. Furthermore, we design a dynamic Gaussian blending basis that explicitly contains the dynamic appearance variations of the input subject to enhance the canonical avatar. The basis can be efficiently blended with a driving expression code to model expression-dependent details, resulting in more natural and faster avatar animation. We further improve reconstruction fidelity through pixel-aligned Gaussian regularization and a two-stage training strategy. At inference, GauBlend generates the canonical Gaussian avatar in a single step. Extensive experiments show that GauBlend achieves state-of-the-art performance in one-shot feed-forward animatable head reconstruction and supports animation at 114 FPS.
