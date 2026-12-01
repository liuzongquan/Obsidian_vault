---
title: "Rational Harmonic Textures: High-Frequency Surface Appearance with Heat Kernels"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40905"
tags: ["Rational Harmonic", "热核纹理", "表面外观"]
---

# Rational Harmonic Textures: High-Frequency Surface Appearance with Heat Kernels

提出Rational Harmonic Textures，用可学习有理三角原子增强热核纹理的局部高频外观。

[阅读原文](https://arxiv.org/abs/2611.40905)

## 内容

arXiv:2611.40905v1 Announce Type: new
Abstract: Heat kernel textures provide an intrinsic representation of surface appearance grounded in discrete Riemannian geometry. However, existing formulations assign a constant color to each kernel, limiting per-kernel expressiveness. Kernel densification and spatial arrangement alone may not fully compensate for this limitation when reconstructing high-frequency details. To address this, we introduce Rational Harmonic Textures, which equip each heat kernel with a compact, spatially varying local appearance field represented by learnable rational trigonometric atoms. Each atom represents a harmonic series with geometrically decaying amplitudes, enriching within-kernel color variation while retaining intrinsic heat-kernel coverage on the surface. During adaptive densification, kernel splitting creates child kernels with new centers and potentially different local tangent frames. Directly copying a parent's appearance parameters to its children can misalign the inherited appearance fields and introduce abrupt changes during optimization. We therefore further derive an analytic reparameterization that jointly adjusts wave vectors and phase offsets to compensate for center shifts and tangent-frame changes when initializing split children. Experiments demonstrate that our method achieves better surface texture reconstruction than the existing heat kernel texture representation.
