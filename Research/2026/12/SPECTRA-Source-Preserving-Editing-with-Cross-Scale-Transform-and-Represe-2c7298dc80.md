---
title: "SPECTRA: Source-Preserving Editing with Cross-Scale Transform and Representation Adaptation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38712"
tags: ["SPECTRA", "图像编辑", "源信息保留"]
---

# SPECTRA: Source-Preserving Editing with Cross-Scale Transform and Representation Adaptation

提出免训练的多尺度方向性源保留策略，配合语义结构门控，改善编辑中的源结构与外观保持。

[阅读原文](https://arxiv.org/abs/2611.38712)

## 内容

arXiv:2611.38712v1 Announce Type: new
Abstract: Text-guided image editing must satisfy two competing objectives: follow the target instruction while retaining source information that should remain unchanged. Existing training-free methods preserve source content through feature injection, attention control, or predefined frequency regions, but typically treat preservation at a coarse representation level. We study the source trajectory itself and find a more structured picture: preservation evidence differs across transform scales, is non-uniform across orientations within a scale, and changes over sampling time. This motivates method, a training-free preservation policy defined over scale, direction, space, and time. At every native sampling step, method decomposes source-reference and target-conditioned clean predictions with a multiscale directional transform. Source-only transform energies determine threshold-free scale- and direction-specific preservation weights, while target-token attention probability mass supplies a spatial gate through Semantic Structure Mass-Odds (ssmo). For appearance-preservation tasks, an optional decoder-cycle residual chroma injection (dcrci) corrects color drift inside the sampling trajectory. The fused clean prediction is returned to the backbone's unmodified DDIM or FlowMatch scheduler, allowing the same interface to operate across Stable Diffusion and transformer flow backbones. Across two appearance-changing and two appearance-preserving benchmarks, method improves source-structure and appearance retention while exposing the expected trade-off with target-text alignment. Controlled ablations further show cross-scale complementarity and that the paired benefit of direction-aware allocation tends to increase with measured source anisotropy.
