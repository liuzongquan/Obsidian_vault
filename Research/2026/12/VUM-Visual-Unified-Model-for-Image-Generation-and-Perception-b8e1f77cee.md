---
title: "VUM: Visual Unified Model for Image Generation and Perception"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40327"
tags: ["VUM", "视觉统一模型", "掩码扩散"]
---

# VUM: Visual Unified Model for Image Generation and Perception

提出VUM，将掩码建模与扩散统一为共享退化空间下的信号恢复，实现单编码器生成与感知。

[阅读原文](https://arxiv.org/abs/2611.40327)

## 内容

arXiv:2611.40327v1 Announce Type: new
Abstract: Unifying visual perception and generation poses a fundamental dichotomy: perception extracts semantics but discards details, while generation synthesizes fine-grained structures. Thus, existing works rely on decoupled architectures, as forcing these opposing information flows into one network inevitably triggers task interference and representation collapse. To break this bottleneck, we introduce the Visual Unified Model (VUM), a native framework that unifies both capabilities within a single architecture. Our key insight is that visual perception and generation can be unified by re-envisioning Masked Image Modeling and Diffusion Processes as complementary facets of data recovery. By establishing a shared degradation space that integrates both masking and noising, VUM optimizes a joint signal recovery objective: simultaneously predicting masked patches and denoising corrupted signals. This objective enforces the dual internalization of semantic abstraction and generative synthesis. Using one shared encoder, VUM achieves competitive image generation and transfers to visual recognition and dense prediction within a single pixel-native model.
