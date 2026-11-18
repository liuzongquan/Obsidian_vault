---
title: "PRUE: A Practical Recipe for Field Boundary Segmentation at Scale"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.27101"
tags: ["PRUE", "田块边界", "U-Net"]
---

# PRUE: A Practical Recipe for Field Boundary Segmentation at Scale

论文系统评测18种田块边界分割模型，提出U-Net组合损失与增强方案，在FTW上达76% IoU和47% object-F1。

[阅读原文](https://arxiv.org/abs/2603.27101)

## 内容

arXiv:2603.27101v3 Announce Type: replace
Abstract: Large-scale maps of field boundaries are essential for agricultural monitoring tasks. Existing deep learning approaches for satellite-based field mapping are sensitive to illumination, spatial scale, and changes in geographic location. We conduct the first systematic evaluation of segmentation and geospatial foundation models (GFMs) for global field boundary delineation using the Fields of The World (FTW) benchmark. We evaluate 18 models under unified experimental settings, showing that a U-Net semantic segmentation model outperforms instance-based and GFM alternatives on a suite of performance and deployment metrics. We propose a new segmentation approach that combines a U-Net backbone, composite loss functions, and targeted data augmentations to enhance performance and robustness under real-world conditions. Our model achieves a 76% IoU and 47% object-F1 on FTW, an increase of 6% and 9% over the previous baseline. Our approach provides a practical framework for reliable, scalable, and reproducible field boundary delineation across model design, training, and inference. We release all models and model-derived field boundary datasets for five countries.
