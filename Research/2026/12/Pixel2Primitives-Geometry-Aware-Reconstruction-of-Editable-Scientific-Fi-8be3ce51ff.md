---
title: "Pixel2Primitives: Geometry-Aware Reconstruction of Editable Scientific Figures"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05044"
tags: ["Pixel2Primitives", "图形重构", "可编辑PPT"]
---

# Pixel2Primitives: Geometry-Aware Reconstruction of Editable Scientific Figures

提出Pixel2Primitives智能体框架，将栅格科研插图重建为原生可编辑PPT元素，并发布P2PBench基准。

[阅读原文](https://arxiv.org/abs/2612.05044)

## 内容

arXiv:2612.05044v1 Announce Type: cross
Abstract: Rasterized scientific figures preserve visual appearance but lack the object structure needed for editing, and existing image-to-code methods struggle to reconcile high visual fidelity with element-level editability. We present Pixel2Primitives, a geometry-aware agentic framework that reconstructs raster scientific figures as PowerPoint slides composed of native, editable elements. A domain-adapted SAM proposes element regions, which a VLM organizes into reconstruction tasks. To decouple visual perception from geometric construction, shapes and connectors are represented as hierarchies of parts, paths, and sample points. A VLM-based critic inspects the predicted geometry overlaid on image crops to correct geometric and structural errors, and numerical fitting then converts the refined observations into parameterized primitives and curves. We also build a scalable data engine that groups fragmented drawing paths in vector PDFs into coherent elements, yielding 98,861 figures with element-level annotations and editable PowerPoint reconstructions. We further introduce P2PBench, a benchmark of 150 scientific figures with expert-verified PowerPoint ground truth, to evaluate visual fidelity and element-level editability across text, shapes, and connections. Extensive experiments show that Pixel2Primitives substantially outperforms existing methods on both criteria.
