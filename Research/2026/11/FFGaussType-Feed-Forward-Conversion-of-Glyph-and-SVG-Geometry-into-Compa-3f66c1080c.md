---
title: "FFGaussType: Feed-Forward Conversion of Glyph and SVG Geometry into Compact Gaussian Assets"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26431"
tags: ["FFGaussType", "字形转3D", "前馈转换"]
---

# FFGaussType: Feed-Forward Conversion of Glyph and SVG Geometry into Compact Gaussian Assets

提出前馈方法将字形与SVG轮廓一次前向转换为紧凑高斯资产，每资产仅需9.1毫秒。

[阅读原文](https://arxiv.org/abs/2611.26431)

## 内容

arXiv:2611.26431v1 Announce Type: new
Abstract: Immersive 3D content allows text and graphical elements, such as subtitles, annotations, and icons, to be placed inside a scene rather than displayed as flat overlays. Placed this way, they respect occlusion and perspective and take on user-assigned materials and lighting while preserving their original shapes. In Gaussian scenes, however, each new glyph or icon requires its own iterative optimization, which limits scalable content creation. We present FFGaussType, which converts extruded glyph and SVG outlines into Gaussian assets in a single forward pass. A point encoder maps anchors sampled on the known surface to a single feature plane, from which a decoder shared by all assets predicts neural Gaussians carrying surface normals. This separates geometric conversion from material and lighting choices, and the feature plane supports image and video coding for compact delivery. We construct a paired dataset of 27,221 glyph and SVG icon assets with anchors and calibrated normal and silhouette renderings, holding out font families for evaluation. Conversion from prepared anchors takes 9.1 ms per asset, at a fraction of the compute and memory of prior baselines. On unseen font families and test icons, FFGaussType achieves $1.62^\circ$ normal error and $0.985$ silhouette IoU, the best among the compared feed-forward converters, matching the fidelity that per-asset fitting needs thousands of steps to reach. The code and dataset will be released after publication.
