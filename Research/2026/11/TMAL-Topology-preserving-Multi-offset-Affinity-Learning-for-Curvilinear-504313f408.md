---
title: "TMAL: Topology-preserving Multi-offset Affinity Learning for Curvilinear Structure Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 67
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.13511"
tags: ["TMAL", "拓扑保持", "曲线分割"]
---

# TMAL: Topology-preserving Multi-offset Affinity Learning for Curvilinear Structure Segmentation

提出TMAL用软亲和与多偏移方向亲和保持曲线拓扑，DRIVE与DeepCrack上Dice、clDice最佳。

[阅读原文](https://arxiv.org/abs/2611.13511)

## 内容

arXiv:2611.13511v1 Announce Type: new
Abstract: Curvilinear structures such as retinal vessels and surface cracks need both pixel-level accuracy and structural continuity. Pixel-wise supervision does not model the connections between pixels, and topology-based losses still produce ordinary masks. Connectivity-based methods predict these connections directly, but they use binary connectivity targets over a fixed local range. Such labels give the same value to thin segments and to thick regions, and they cannot describe connections at larger offsets. To address these limitations, we propose Topology-preserving Multi-offset Affinity Learning (TMAL). TMAL uses soft affinities that emphasize thin regions near the boundary, and it predicts directional affinities at several offsets to reach further. It then combines these affinities with weights that come from the decoder features, so local continuity and wider context are used together. An auxiliary segmentation branch adds region-level supervision and keeps the overlap accuracy high. On the retinal vessel dataset DRIVE and the crack inspection dataset DeepCrack, TMAL reaches the highest Dice, IoU, and clDice scores, and it greatly reduces the connected-component error $\Delta\beta\_0$. Code is available at https://github.com/suho-han/TMAL.
