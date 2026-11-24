---
title: "Coarse3D: Controllable and Faithful Sparse Structure Generation for Image-to-3D"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41231"
tags: ["Coarse3D", "稀疏结构生成", "图生3D"]
---

# Coarse3D: Controllable and Faithful Sparse Structure Generation for Image-to-3D

提出朝向可控且与输入图像一致的稀疏体素结构生成模型，可直接替换现有粗阶段。

[阅读原文](https://arxiv.org/abs/2610.41231)

## 内容

arXiv:2610.41231v2 Announce Type: replace-cross
Abstract: Coarse-to-fine 3D-native generation relies heavily on the first-stage sparse structure, which determines the global orientation and overall geometry for subsequent refinement. However, existing coarse generators suffer from two key limitations: their orientation is difficult to control due to ambiguous semantic canonicalization, and their structures are often inconsistent with input images due to weak 2D-3D grounding. We propose Coarse3D, a sparse-structure generation model that produces orientation-controllable and structurally faithful voxel geometry from arbitrary unposed images. Coarse3D introduces three designs: a first-frame anchored canonical space that aligns generation with the first input view while preserving object-centric normalization; a dual-tower DiT that couples generation with auxiliary feed-forward reconstruction to learn spatially grounded features; and spatial-prior guided attention that regularizes cross-attention with pixel-to-voxel correspondence. Coarse3D can directly replace the coarse stage of existing pipelines. Experiments show that it substantially improves sparse structure quality and consistently enhances final 3D generation, achieving state-of-the-art performance.
