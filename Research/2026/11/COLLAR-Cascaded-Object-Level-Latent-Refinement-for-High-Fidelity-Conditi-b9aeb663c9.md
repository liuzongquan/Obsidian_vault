---
title: "COLLAR: Cascaded Object-Level Latent Refinement for High-Fidelity Conditional Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.00954"
tags: ["COLLAR", "扩散Transformer", "对象级控制"]
---

# COLLAR: Cascaded Object-Level Latent Refinement for High-Fidelity Conditional Generation

提出免训练级联对象级潜变量精炼框架COLLAR，通过视野扩展与跨尺度语义对齐提升局部对象控制精度。

[阅读原文](https://arxiv.org/abs/2606.00954)

## 内容

arXiv:2606.00954v2 Announce Type: replace
Abstract: Achieving high-fidelity object-level control in Diffusion Transformers remains a significant challenge despite the introduction of structural priors like depth and Canny maps. Current object-level conditional generation methods frequently suffer from visual artifacts and struggle to maintain precise control over objects within small localized regions. To address these limitations, we propose Cascaded Object-Level Latent Refinement (COLLAR), a training-free framework that progressively optimizes object-level features via the Field-of-View (FoV) expansion. First, we propose the Cross-Scale Semantic Alignment (CSSA) module to address spatial-semantic gaps by injecting object-level features into extended-FoV branches via attention mechanisms. To further optimize these features, the Cyclic Feature Injection (CFI) module introduces a reciprocal background feedback mechanism. It leverages a frequency-based adaptive strategy to selectively update the global backbone with context-aligned local information. Finally, the extended-FoV branch serves as a hub for integrating context-aligned object-level features into the global generation process. Experiments on COCO-MIG and COCO-POS demonstrate competitive performance across spatial fidelity, semantic alignment, and image quality, with COLLAR achieving the strongest spatial alignment under Canny conditioning and the lowest FID on COCO-MIG under depth conditioning.
