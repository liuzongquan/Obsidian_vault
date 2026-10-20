---
title: "Multi-View Structural Representations for Physically-Consistent TeX Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.25695"
tags: ["MVR-MoE", "多视角表示", "TeX生成"]
---

# Multi-View Structural Representations for Physically-Consistent TeX Generation

论文提出MVR-MoE多视角路由混合专家框架，从红外与可见光图像学习多视角结构表示生成物理一致TeX。

[阅读原文](https://arxiv.org/abs/2610.25695)

## 内容

arXiv:2610.25695v1 Announce Type: new
Abstract: Infrared and visible images provide complementary cues for low-light image generation, and physics-based methods can better exploit this complementarity. However, existing physics-based methods still rely heavily on paired data. To address these limitations, we propose Multi-View Routing Mixture-of-Experts (MVR-MoE), a framework for physically consistent TeX generation that learns multi-view structural representations. MVR-MoE mines intrinsic structural cues from infrared and visible images to organize them into multi-view representations, while the proposed multi-view hyper connections expand the feature space and preserve both shared evidence and modality-specific details. A hierarchical routing mechanism further regulates feature utilization at both the structural-view level and the expert level, enabling adaptive exploitation of heterogeneous cues. The predicted temperature, emissivity, and texture maps are constrained by the Stefan-Boltzmann law to ensure physically consistent. Extensive experiments on challenging datasets demonstrate that MVR-MoE achieves superior robustness and discriminability while remaining lightweight.
