---
title: "VisFlow: Interpretable Flow Matching for Visibility Reconstruction, Characterization, and Recognition"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31892"
tags: ["VisFlow", "可见性图", "流匹配"]
---

# VisFlow: Interpretable Flow Matching for Visibility Reconstruction, Characterization, and Recognition

VisFlow结合连续SDF与显式多边形演化，做可见性图的几何重建与刻画，可见关系保留率提升20%。

[阅读原文](https://arxiv.org/abs/2610.31892)

## 内容

arXiv:2610.31892v1 Announce Type: cross
Abstract: Methods for learning continuous representations, such as latent manifolds, are fundamental and ubiquitous in modern machine learning. Yet many geometric objects combine continuous shape information with discrete combinatorial structure. This combination presents a fundamental challenge for representation learning because small geometric perturbations can induce abrupt changes in the underlying discrete representation. As a result, the smoothness assumptions that make continuous representations effective no longer hold. Polygons provide a canonical example. Their vertex locations vary continuously, but infinitesimal changes in geometry can dramatically alter the associated visibility graph. Existing methods address the inverse mapping from visibility graphs to polygon geometry using vertex-, triangulation-, or signed-distance-function (SDF)-based representations. Vertex- and triangulation-based approaches construct polygons through explicit geometric operations. However, they are less effective at modeling the relationship between geometry and visibility. SDF-based approaches capture this relationship more naturally. Their intermediate states, however, do not correspond to explicit stages of polygon construction. We present VisFlow, a novel, interpretable flow formulation that combines continuous SDF representations with explicit polygon evolution. We evaluate VisFlow on Visibility Reconstruction and Visibility Characterization. Visibility Reconstruction generates one polygon consistent with a visibility graph (G), while Visibility Characterization characterizes all such polygons. VisFlow maintains 20% more visibility relations on Visibility Reconstruction and improves coverage by 30% on Visibility Characterization compared to state-of-the-art methods.
