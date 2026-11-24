---
title: "ComposeAnything: Composite Object Priors for Text-to-Image Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2505.24086"
tags: ["2.5D物体先验", "布局控制", "文生图"]
---

# ComposeAnything: Composite Object Priors for Text-to-Image Generation

提出ComposeAnything，用可编辑2.5D复合物体先验引导扩散，在T2I-CompBench等提升空间与计数表现。

[阅读原文](https://arxiv.org/abs/2505.24086)

## 内容

arXiv:2505.24086v2 Announce Type: replace
Abstract: Layout-based compositional methods improve text-to-image generation by specifying where objects should appear, but most rely on sparse 2D constraints with limited appearance, occlusion, and depth-aware cues. We show that compositional generation can be substantially improved by replacing purely geometric guidance with an editable visual prior for diffusion initialization. We introduce ComposeAnything, an inference-time framework built around a 2.5D Composite Object Prior, an editable RGB image that specifies object appearance, layout, scale, and depth-aware ordering. We transfer this prior through Prior-Guided Diffusion, which combines Object Prior Reinforcement (OPR) to preserve object structure and appearance with Spatial-Controlled Denoising (SCD) to improve region-text alignment and reduce semantic leakage. Early guidance preserves the prior structure, after which standard denoising refines the image coherently. Extensive evaluations on T2I-CompBench, NSR-1K, and GenEval show strong gains in spatial reasoning, 3D-spatial relations, counting, and surreal compositions while maintaining visual quality and efficiency.
