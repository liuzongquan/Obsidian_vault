---
title: "Local Background Fitting for Reference-Based Localization of Generative Image Edits"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02112"
tags: ["ReferenceContrast", "编辑定位", "图像溯源"]
---

# Local Background Fitting for Reference-Based Localization of Generative Image Edits

提出ReferenceContrast，用参考图拟合局部背景以定位生成式图像编辑区域，IoU达89.27%。

[阅读原文](https://arxiv.org/abs/2612.02112)

## 内容

arXiv:2612.02112v1 Announce Type: new
Abstract: Generative image editing can alter textures and colors outside the intended edit region. These changes make it difficult to localize an edit even when the original image is available. We propose ReferenceContrast, which uses the archived reference to estimate the background component of the observed differences. After aligning the image pair and reducing the blur mismatch between the images, the method fits reference-derived responses for reconstruction, smoothing, and residual displacement over a neighborhood around each location. A shared two-pass readout uses the remaining differences together with the original image-pair features to refine the edit mask. Across 600 test sources, ReferenceContrast achieved the highest intersection over union (IoU) among the evaluated methods on unperturbed full editor outputs in each of three domains, averaging 89.27% at a threshold of 0.5. With frozen calibrated thresholds, it achieved 95.26% IoU on the original CoCoGlide pairs and 87.82% on MagicBrush. Under local reference warping and query blur followed by JPEG compression, it improved full-output IoU over the matched same-input control by 2.90 and 2.74 percentage points, respectively, using the frozen calibrated thresholds. The corresponding gains on 120 independent sources were 2.93 and 3.34 points.
