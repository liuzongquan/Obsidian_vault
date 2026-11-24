---
title: "OrthoLatentCAD: Orthographic Spatial Latents for Hand-Drawn CAD Program Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28646"
tags: ["OrthoLatentCAD", "手绘CAD", "正交视图"]
---

# OrthoLatentCAD: Orthographic Spatial Latents for Hand-Drawn CAD Program Generation

构建Hand2CAD基准并提出正交空间潜在表示，从三视图生成可执行CAD程序。

[阅读原文](https://arxiv.org/abs/2611.28646)

## 内容

arXiv:2611.28646v1 Announce Type: new
Abstract: Freehand orthographic drawings capture early design intent, yet recovering executable sketch--extrude CAD programs from raster front, right, and top views remains challenging: noisy, dimension-free 2D layouts must be reconciled into an ordered construction history. We introduce Hand2CAD, a benchmark of 215K ABC-derived synthetic orthographic-drawing--CAD program pairs and 1,000 real three-view sets drawn by CAD-trained participants. Recovering CAD programs from orthographic drawings requires both cross-view geometric reasoning and alignment between visual features and program representations. We propose OrthoLatentCAD to address these two challenges. It fuses local geometry with global context on canonical planes, exchanges evidence between paired plane lines indexed by the same shared-axis coordinate, and maps the spatial representation to ordered program latents through queries inherited from a frozen CAD autoencoder. Across the evaluated one- to three-view configurations, OrthoLatentCAD outperforms protocol-matched baselines in procedural accuracy, compiled geometry, and CAD-kernel validity while benefiting from additional views. Without real-data fine-tuning, it also outperforms the baselines on held-out real drawings. We will release the dataset, code, and evaluation scripts.
