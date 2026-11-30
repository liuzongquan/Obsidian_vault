---
title: "Underdraw: Curve-Space Completion for Amodal Image Vectorization"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36075"
tags: ["Underdraw", "图像矢量化", "曲线补全"]
---

# Underdraw: Curve-Space Completion for Amodal Image Vectorization

Underdraw在曲线空间补全被遮挡图形，用小语言模型预测SVG曲线段并保持可见重建保真度。

[阅读原文](https://arxiv.org/abs/2611.36075)

## 内容

arXiv:2611.36075v1 Announce Type: new
Abstract: Image vectorization converts raster images into editable vector graphics, yet conventional methods often reproduce only what is visible: shapes cut by a foreground layer stay cut, and the cut shows as soon as that layer is moved. Some recent approaches recover the hidden content by completing it in pixel space and converting the result back to vectors. We instead complete the occluded shapes in curve space. A large-scale census of published SVGs, whose layers retain what designers drew beneath foreground elements, shows that contour truncation and fragment separation dominate real occlusions, that the geometric heuristics we tested recover only a limited share of the hidden shapes, and that a sizable share of occlusion boundaries hide nothing, so forced completion does harm. We therefore build Underdraw around a small language model over SVG commands: conditioned on the visible curves, it predicts the curve segments that span each gap, or returns KEEP to leave the base reconstruction unchanged. To give the model geometric context of the kind it was trained on, a full-image anchor map, predicted in a single forward pass and supervised by designer-placed anchors and the junctions of the planarized visible geometry, provides global anchor cues; a layered fitter combines these cues with visible contours and estimated layer order to recover compact visible paths and the gap endpoints for completion; and constrained assembly integrates the predicted curves into the layered SVG. Generative inference is thus confined to the missing vector geometry, with no pixel-space synthesis and no subsequent raster-to-vector conversion. Experiments show that Underdraw recovers occluded shapes that visible-only vectorization leaves truncated while preserving the fidelity of the visible reconstruction, all within a lightweight raster-to-vector pipeline.
