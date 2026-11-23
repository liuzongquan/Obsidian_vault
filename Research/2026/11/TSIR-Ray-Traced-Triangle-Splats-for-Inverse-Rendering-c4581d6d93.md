---
title: "TSIR: Ray-Traced Triangle Splats for Inverse Rendering"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27030"
tags: ["TSIR", "逆渲染", "三角形splats"]
---

# TSIR: Ray-Traced Triangle Splats for Inverse Rendering

提出两阶段逆渲染方法，从多视图重建可重光照三角形splats，重光照质量优于对比基线。

[阅读原文](https://arxiv.org/abs/2611.27030)

## 内容

arXiv:2611.27030v1 Announce Type: new
Abstract: Inverse rendering enables realistic relighting for visual effects and augmented reality. However, overlapping Gaussian primitives complicate surface recovery and require costly multi-layer traversal and compositing for light transport. We propose TSIR, a two-stage inverse rendering method that reconstructs relightable triangle splats from multi-view images. The first stage prepares opaque triangle splats with learnable vertex shading normals. The second stage directly traces these surfaces to estimate materials through Monte Carlo integration of direct illumination and indirect reflections, reducing reliance on multi-layer compositing. Anti-aliasing improves rendering quality while maintaining efficiency. Experiments demonstrate higher relighting quality than the evaluated baselines and more efficient anti-aliasing than supersampling.
