---
title: "UniverSat: Resolution- and Modality-Agnostic Transformers for Earth Observation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.23503"
tags: ["UniverSat", "通用图块编码器", "对地观测"]
---

# UniverSat: Resolution- and Modality-Agnostic Transformers for Earth Observation

提出分辨率与模态无关的ViT骨干UniverSat，共享权重编码任意分辨率与传感器图块。

[阅读原文](https://arxiv.org/abs/2606.23503)

## 内容

arXiv:2606.23503v2 Announce Type: replace
Abstract: Vision Transformers (ViT) dominate computer vision. However, their reliance on rigid patch projectors hinders transfer to Earth Observation (EO), where input modalities, scales, and resolutions vary widely. We introduce UniverSat, a ViT-style backbone built around a Universal Patch Encoder that maps patches from arbitrary spatial, spectral, and temporal resolutions, and from both optical and non-optical sensors, into a shared embedding space with a shared set of weights. This enables training a single model on heterogeneous multimodal corpora via self-supervision, yielding robust, sensor-agnostic spatial features. We validate this approach with strong results across classification and segmentation on standard EO benchmarks from GeoBench, PANGEABench, and SpectralEarth. Our code and models are available at https://github.com/gastruc/UniverSat.
