---
title: "VLSplat: Vision-Language Guided Object-Centric 3D Gaussian Splatting via Scene Graph"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.01939"
tags: ["VLSplat", "3D高斯", "场景图"]
---

# VLSplat: Vision-Language Guided Object-Centric 3D Gaussian Splatting via Scene Graph

提出VLSplat，用视觉语言模型提供物体级先验并用场景图细化3D高斯语义表示。

[阅读原文](https://arxiv.org/abs/2611.01939)

## 内容

arXiv:2611.01939v1 Announce Type: cross
Abstract: Learning semantic representations for 3D Gaussian Splatting has recently emerged as a promising direction for 3D scene understanding. However, existing 2D-to-3D semantic lifting approaches rely primarily on 2D segmentation supervision and lack object-level priors, causing the learned representation to be driven by local mask evidence rather than holistic object structure. In this paper, we present VLSplat, a vision-language guided approach for object-centric semantic lifting in 3D Gaussian Splatting. Our method augments mask-based lifting with object-level semantic priors derived from vision-language models and refines Gaussian representations using an object-group scene graph. The refinement is performed through two language-guided modules: intra-group refinement suppresses semantic noise within object groups, while inter-group acquisition expands object support regions by incorporating structurally relevant candidates from neighboring groups. Extensive experiments on indoor scene datasets demonstrate that VLSplat improves the semantic consistency and structural completeness of object-level categories. Our code and models are available at https://vlsplat.github.io/.
