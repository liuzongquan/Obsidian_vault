---
title: "LC-ISP Benchmark: Learning Advanced ISP with Live and Capture Streams"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.19284"
tags: ["LC-ISP", "ISP基准", "RAW-to-sRGB"]
---

# LC-ISP Benchmark: Learning Advanced ISP with Live and Capture Streams

发布LC-ISP基准，利用相机预览与拍照流构建5.39万对齐样本，支持数据驱动ISP训练与评测。

[阅读原文](https://arxiv.org/abs/2611.19284)

## 内容

arXiv:2611.19284v1 Announce Type: new
Abstract: High-quality paired RAW-to-sRGB datasets are essential for data-driven ISP, yet existing datasets often rely on cross-device collection, causing misalignment and failing to faithfully reflect real capture conditions. We therefore introduce LC-ISP, a large-scale benchmark built from the intrinsic gap between a camera's live preview and offline capture streams. LC-ISP contains 53.9k spatially aligned groups, each comprising live RAW/live sRGB and multi-frame fused RGB/capture sRGB, and covers day, night, indoor, outdoor, and HDR scenes. It also provides capture-stream intermediates for modular supervision. We further develop a compact two-stage baseline that uses these intermediates as auxiliary targets. Under a 2.5-GFLOP budget for 448$\times$448 RAW inputs, it outperforms the strongest single-frame baseline by over 2 dB PSNR while improving texture, denoising, and color reproduction. LC-ISP supports realistic benchmarking, the design of supervision strategies, and the development of lightweight ISP models.
