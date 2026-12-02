---
title: "Geometry Gaussians: Decoupling Appearance and Geometry in Gaussian Splatting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.05124"
tags: ["Geometry Gaussians", "3DGS", "透明度解耦"]
---

# Geometry Gaussians: Decoupling Appearance and Geometry in Gaussian Splatting

为3D高斯增加几何透明度以解耦外观与几何，透明材质下渲染与几何更优。

[阅读原文](https://arxiv.org/abs/2606.05124)

## 内容

arXiv:2606.05124v2 Announce Type: replace-cross
Abstract: 3D Gaussian Splatting (3DGS) has been a great success for novel view synthesis and surface reconstruction, but current approaches render color and geometry from the same per splat opacity. This assumes that the observed color and foremost surface lie at the same location, which fails on transparent materials, where the color originates from behind the surface. Ray-tracing extensions have modeled the light transport for such cases, but at the cost of efficiency. In this work, we bypass ray-tracing, equip each splat with an additional geometric opacity, and treat the resulting discrepancy between appearance and geometry as a signal rather than an error. We couple the two opacities only where appropriate to restrict multi-view photometric consistency to non-Lambertian regions, and to make geometric priors reliable at scene scale. On both synthetic and real-world benchmarks with challenging materials, our method achieves the best rendering and geometry among rasterization methods and is competitive with ray-tracing approaches while training several times faster.
