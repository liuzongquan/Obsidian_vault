---
title: "ContiStyle3D: Continuous Reference-Guided 3D Stylization with Texture-Color Control"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05511"
tags: ["ContiStyle3D", "3D风格化", "纹理颜色解耦"]
---

# ContiStyle3D: Continuous Reference-Guided 3D Stylization with Texture-Color Control

提出ContiStyle3D在TRELLIS潜空间实现连续解耦的纹理-颜色3D风格化，兼容多种3D骨干。

[阅读原文](https://arxiv.org/abs/2612.05511)

## 内容

arXiv:2612.05511v1 Announce Type: new
Abstract: Disentangling texture and color in 3D stylization remains challenging, as both attributes interact through a shared nonlinear decoder, making independent control difficult. We propose \textbf{\ourmethod}, a novel framework for continuous and disentangled texture-color stylization in TRELLIS structured latent space. Our approach first constructs a texture-enhanced carrier while preserving the source geometry, then independently fits color transformations to the original and textured carriers. The resulting four latent endpoints define an interaction-aware bilinear surface, enabling smooth, continuous control over texture and color while exactly preserving all four endpoint states. Unlike conventional additive interpolation, our formulation explicitly models the interaction between texture and color transformations, allowing the color direction to adapt to varying texture strengths. Extensive experiments across TRELLIS.1, TRELLIS.2, and Hunyuan3D 2.1 demonstrate the generalizability of our approach across different 3D generation backbones, while preserving content structure and enabling flexible two-attribute stylization.
