---
title: "ELite++: Efficient Lifelong LiDAR Mapping via Window-Based Registration and Voxel Ratio Maps"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40365"
tags: ["ELite++", "LiDAR建图", "动态去除"]
---

# ELite++: Efficient Lifelong LiDAR Mapping via Window-Based Registration and Voxel Ratio Maps

提出基于窗口配准与体素比率图的终身LiDAR建图，动态物体去除更好，运行时间降至11%。

[阅读原文](https://arxiv.org/abs/2611.40365)

## 内容

arXiv:2611.40365v1 Announce Type: cross
Abstract: Long-term LiDAR mapping requires clean and consistent static maps across repeated sessions in dynamic environments. Existing lifelong mapping pipelines combine session alignment, dynamic filtering, and map update, but repeated dense point-wise updates and candidate-dependent alignment can limit scalability. To tackle these issues, we present ELite++, an efficient extension of ELite that combines automatic window-based registration, aligned-session dynamic object removal, and compact Voxel Ratio Map integration. ELite++ removes transient objects while preserving static structures through hit-exposure voxel stability, local ground protection, and structure-aware refinement. Experiments on diverse LiDAR datasets show improved dynamic object removal over existing DOR methods, preserved multi-session alignment quality, and runtime reduced to 11% of the original pipeline.
