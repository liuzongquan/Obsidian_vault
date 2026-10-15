---
title: "MagicGarment: Benchmarking Single-Image Standalone 3D Garment Reconstruction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19623"
tags: ["服装重建", "单图3D", "MagicGarment"]
---

# MagicGarment: Benchmarking Single-Image Standalone 3D Garment Reconstruction

提出MagicGarment基准含1518个服装资产，并给出服装感知参考基线GSR与FTR-LoRA。

[阅读原文](https://arxiv.org/abs/2610.19623)

## 内容

arXiv:2610.19623v1 Announce Type: new
Abstract: Single-image 3D reconstruction has advanced rapidly, yet standalone garments remain challenging due to thin-shell geometry, open boundaries, and layered structures. Existing datasets and evaluation protocols provide limited support for systematic evaluation in this setting. We introduce MagicGarment, a benchmark for single-image standalone 3D garment reconstruction with 1,518 professionally constructed assets across 17 composite garment types, aligned multimodal annotations, and a unified evaluation protocol. We further establish a garment-aware reference baseline by adapting a pretrained image-to-3D backbone at two levels: Grounded Semantic Refinement (GSR) provides garment-focused visual conditioning, while Flow-Time-Route LoRA (FTR-LoRA) adapts the frozen 3D generative backbone using flow-timestep, token-routing, and expert-load information. Experiments demonstrate MagicGarment's benchmark utility and the effectiveness of garment-aware adaptation. Project page: https://1019538157.github.io/MagicGarment/.
