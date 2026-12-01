---
title: "Semantically Disentangled Attention for Multi-Camera Road Segmentation under Missing Camera Conditions"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39878"
tags: ["多相机分割", "道路分割", "缺失相机"]
---

# Semantically Disentangled Attention for Multi-Camera Road Segmentation under Missing Camera Conditions

针对自动驾驶赛车相机缺失问题，提出语义解耦注意力与两阶段课程学习提升Road IoU。

[阅读原文](https://arxiv.org/abs/2611.39878)

## 内容

arXiv:2611.39878v1 Announce Type: cross
Abstract: Road surface segmentation is an important perception task for autonomous racing that requires robust perception with low latency and memory requirements. To achieve robust semantic segmentation accuracy, multiple cameras are used within a multi-camera sensor fusion formulation. However, existing multi-camera methods assume that both cameras are always available during training and inference. This assumption is not guaranteed in autonomous racing, as camera failure due to adverse environmental or mechanical conditions is possible, resulting in the \textit{missing camera problem}. To address this, we propose a novel multi-camera road segmentation framework comprising a learned null image substitution module, a semantically disentangled attention module, dual ASPP decoder heads, and an inter-camera label consistency module. To account for varying sensor configurations including single missing camera data, a two-stage curriculum learning strategy is adopted, where the first stage learns inter-camera representations from fully-available data. The trained framework is then fine-tuned and adapted to single missing camera data using configuration-aware losses and camera presence flags. A comparative analysis on the RoRaTrack autonomous racing dataset demonstrates that the proposed framework consistently improves average available camera Road~IoU and substantially improves average missing camera Road~IoU over baseline algorithms.
