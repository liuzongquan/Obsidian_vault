---
title: "Freedom to Group: Gaussian Object Representations for Volumetric Instance Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.06273"
tags: ["Freedom to Group", "体积实例分割", "高斯表示"]
---

# Freedom to Group: Gaussian Object Representations for Volumetric Instance Segmentation

提出学习局部高斯基元及其对象归属定义连续实例场，四个细胞核队列平均实例F1达86.34%、全景质量68.25%，优于最强基线2.29与2.34个点。

[阅读原文](https://arxiv.org/abs/2612.06273)

## 内容

arXiv:2612.06273v1 Announce Type: new
Abstract: Recovering irregular nuclei as complete, separate objects is essential for quantitative 3D microscopy, where fragmentation distorts object counts and measured shapes. We introduce Freedom to Group, a novel volumetric instance representation framework in which learned local Gaussian elements and their object memberships directly define continuous instance fields. Given a 3D intensity volume, a network jointly refines Gaussian geometry and membership in object slots under volumetric instance-mask supervision. Elements with different positions, extents, and orientations can thus represent one irregular object. Across four nuclear test cohorts, Freedom to Group leads the evaluated methods in mean instance F1 (86.34\%) and panoptic quality (68.25\%), exceeding the strongest baseline by 2.29 and 2.34 percentage points, respectively. On held-out bone-marrow scans, it improves instance F1 from 74.67\% to 78.81\% while reducing the fraction of nuclei involved in split errors from 11.71\% to 1.79\% relative to fine-tuned CellposeDINO. Experiments with separately trained models on CT, electron microscopy, and MRI demonstrate applicability beyond nuclear microscopy. The predicted Gaussian parameters and memberships can be stored to render instance fields on different voxel grids without re-encoding the image. Freedom to Group offers a new perspective on volumetric instance segmentation: learning complex objects as groups of adaptable local shape elements with a shared identity and continuous, grid-independent instance fields.
