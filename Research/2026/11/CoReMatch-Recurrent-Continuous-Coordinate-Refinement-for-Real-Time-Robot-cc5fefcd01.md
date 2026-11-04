---
title: "CoReMatch: Recurrent Continuous Coordinate Refinement for Real-Time Robotic Feature Matching"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.03932"
tags: ["CoReMatch", "特征匹配", "连续坐标细化"]
---

# CoReMatch: Recurrent Continuous Coordinate Refinement for Real-Time Robotic Feature Matching

提出CoReMatch连续坐标回归匹配框架，精度超Efficient LoFTR且快10倍。

[阅读原文](https://arxiv.org/abs/2611.03932)

## 内容

arXiv:2611.03932v1 Announce Type: cross
Abstract: Feature matching underpins many robotic perception tasks, including visual localization, mapping, SLAM, and autonomous navigation. Existing semi-dense matchers predict confidence on fixed grids, limiting correspondences to predefined locations and requiring costly high-resolution grids for precise localization. We present CoReMatch (Coordinate Refinement Match), a recurrent framework that refines correspondences directly in continuous coordinate space rather than predicting discrete confidence maps. CoReMatch progressively improves correspondence estimates by propagating information across iterations. At the coarse stage, a Deep Aggregated Transformer captures global context and iteratively updates correspondence coordinates, while a lightweight regression head further sharpens their localization. Experiments on indoor and outdoor benchmarks show that CoReMatch strikes a strong balance between accuracy and efficiency, outperforming Efficient LoFTR in accuracy while running more than 10x faster on embedded edge hardware. These results demonstrate that recurrent coordinate refinement offers an efficient and scalable approach to real-time feature matching for robotic perception.
