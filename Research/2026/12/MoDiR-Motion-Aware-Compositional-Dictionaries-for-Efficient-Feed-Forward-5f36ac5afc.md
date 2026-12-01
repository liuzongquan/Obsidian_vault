---
title: "MoDiR: Motion-Aware Compositional Dictionaries for Efficient Feed-Forward 4D Reconstruction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38529"
tags: ["MoDiR", "4D重建", "token压缩"]
---

# MoDiR: Motion-Aware Compositional Dictionaries for Efficient Feed-Forward 4D Reconstruction

提出运动感知token约简方法，用跨帧运动线索构建字典，长序列几何估计推理提速最多4.3倍。

[阅读原文](https://arxiv.org/abs/2611.38529)

## 内容

arXiv:2611.38529v1 Announce Type: new
Abstract: Recent feed-forward 4D reconstruction models recover 3D scene geometry and motion directly from video, but their reliance on global attention to combine information across frames makes long sequences costly to process. In multi-view 3D reconstruction, token merging reduces this cost by assigning tokens with similar features to a shared representative. However, in dynamic videos, we observe that patches with similar features can correspond to different 3D positions and that tokens matched to the same representative can produce substantially different attention outputs. Based on these observations, we propose MoDiR, a motion-aware token reduction method that selects representative tokens and combines their attention outputs using token-specific weights. MoDiR samples spatial representatives and uses cross-frame motion cues to select temporal representatives, then combines the two sets to form the dictionary. MoDiR then fits the remaining token features as sparse convex combinations of dictionary entries and reuses the fitted weights to approximate global attention outputs for selected tokens that pass the fit test. Extensive experiments across multiple feed-forward reconstruction models and datasets show a favorable trade-off between accuracy and efficiency in geometry estimation and 3D point tracking, with up to a $4.3\times$ inference speedup for long-sequence geometry estimation.
