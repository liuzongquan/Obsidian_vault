---
title: "RootDown: Deploying and Benchmarking Models for Beet-Root Detection on Edge Devices"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32275"
tags: ["SAM 3", "甜菜根检测", "边缘部署"]
---

# RootDown: Deploying and Benchmarking Models for Beet-Root Detection on Edge Devices

构建甜菜根检测基准，用SAM 3自动生成框替代人工标注，并在树莓派5+Hailo上评测边缘推理。

[阅读原文](https://arxiv.org/abs/2610.32275)

## 内容

arXiv:2610.32275v1 Announce Type: new
Abstract: Quality inspection of sugar beets after harvest and storage is critical to preserve sugar content and ensure optimal processing efficiency. The transfer of harvested beets to field clamps or trucks provides an opportunity to visually inspect individual beets automatically on loader conveyors. However, this is a challenging task as the large number of beets causes partial overlap and occlusion, complicating both annotation and detection. In this work, we propose an end-to-end image-based pipeline for detecting partially occluded sugar beets in loading scenarios as a first step toward automated quality inspection. We introduce a dedicated benchmark and present an automatic annotation strategy that leverages the SAM 3 foundation model to generate bounding boxes. We compare models trained on manually annotated and automatically generated labels. Additionally, we investigate deployment considerations by benchmarking multiple inference configurations, including execution on an edge device, under realistic operational constraints regarding precision, inference time and power consumption. Our results show that, despite substantial occlusion and inherent annotation ambiguity, foundation-model-based labels can substitute for a substantial share of manual annotation, trading labeling effort for data volume at a modest accuracy cost. Furthermore, we demonstrate that a Raspberry Pi 5 equipped with a Hailo accelerator enables high-performance, low-power inference, making it a practical solution for mobile outdoor deployment.
