---
title: "AGPF: Dynamic Source Selection for Feature Pyramid Fusion"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.19836"
tags: ["AGPF", "特征金字塔", "目标检测"]
---

# AGPF: Dynamic Source Selection for Feature Pyramid Fusion

AGPF让特征金字塔每个输出位置动态选择跨尺度上下文，在COCO检测和分割上稳定优于FPN。

[阅读原文](https://arxiv.org/abs/2611.19836)

## 内容

arXiv:2611.19836v1 Announce Type: new
Abstract: Feature pyramids provide dense predictors with features at several spatial resolutions. However, it remains largely unexplored which pyramid levels each output location should aggregate information from. We investigate this question by allowing each output location to attend to features from every pyramid level and measuring how attention is distributed across scales. Surprisingly, locations on the finest output grid allocate approximately 75\% of their attention to features two levels coarser, rather than to the current or adjacent levels. Even on the same output grid, the balance shifts toward coarser features as object size increases.
These observations motivate Asymmetric Global Pyramid Fusion (AGPF), a neck that preserves the original output grids while allowing each location to dynamically select its contextual sources across scales. Each location interacts with a multiscale memory whose features are aligned in image coordinates, enabling flexible cross-scale aggregation without altering prediction resolutions. Compared with FPN, AGPF improves all 19 object detection and all seven instance segmentation configurations evaluated on COCO. A single fusion block improves Cascade Mask R-CNN by 1.7 box AP and 2.3 mask AP, and the gains consistently transfer to semantic and panoptic segmentation.
