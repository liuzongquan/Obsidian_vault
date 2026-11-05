---
title: "RegimeVGGT: Layer-Wise Spatially Preserving Redundancy Removal for Visual Geometry Grounded Transformer"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.18439"
tags: ["RegimeVGGT", "VGGT加速", "层级压缩"]
---

# RegimeVGGT: Layer-Wise Spatially Preserving Redundancy Removal for Visual Geometry Grounded Transformer

提出免训练RegimeVGGT按层功能分区做U形压缩，在重建质量持平时相对VGGT*提速6.7倍。

[阅读原文](https://arxiv.org/abs/2606.18439)

## 内容

arXiv:2606.18439v2 Announce Type: replace
Abstract: Visual Geometry Grounded Transformer (VGGT) recovers dense 3D scene structure from multi-view images in one forward pass, but quadratic cross-frame attention limits its scalability. Existing training-free accelerators exploit token, frame, or attention redundancy; we investigate how layer-wise functional roles can guide compression. Our spectral, probing, and causal analyses reveal three regimes: shallow layers lack cross-view structure, middle layers drive cross-view alignment, and deep layers are redundant for dense geometry yet their cross-frame attention remains essential for pose. RegimeVGGT applies layer-wise U-shaped compression along two axes: Saliency-Guided Banded Merging protects geometry- and edge-salient tokens, while Selectively Protected K/V Downsampling preserves cross-frame spatial coverage and the pose-critical path through a phase-shifted spatial grid, a reference-frame anchor, and uncompressed camera/register tokens. Without any training, RegimeVGGT achieves a 6.7x speedup over the memory-optimized VGGT\* at matched reconstruction quality. Project page: https://tracyou07.github.io/regimevggt/
