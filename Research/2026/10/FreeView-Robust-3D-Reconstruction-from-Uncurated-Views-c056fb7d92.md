---
title: "FreeView: Robust 3D Reconstruction from Uncurated Views"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.33656"
tags: ["FreeView", "3D重建", "干扰视图剔除"]
---

# FreeView: Robust 3D Reconstruction from Uncurated Views

免训练框架先用集合级共识选参考视图，再融合视觉与几何证据剔除干扰视图，实现非精选视图集合的鲁棒重建。

[阅读原文](https://arxiv.org/abs/2610.33656)

## 内容

arXiv:2610.33656v1 Announce Type: new
Abstract: Reconstructing a coherent 3D scene from uncurated image collections remains challenging due to the presence of irrelevant or non-overlapping views. Recent work has shown that feed-forward reconstruction models contain internal view-consistency signals that support distractor rejection. However, reference-conditioned filtering relies on a curated clean reference, which is not guaranteed in practical image collections. To address this limitation, we introduce FreeView, a training-free framework that jointly selects a filtering reference and rejects distractor views from an uncurated collection. FreeView leverages collection-level consensus to identify a representative view that serves as a reliable reference for filtering. It then adapts view rejection to each input collection by combining complementary visual and geometric evidence. This approach preserves useful views under substantial appearance and viewpoint variations while rejecting distractors. FreeView integrates with both VGGT and pi^3, removing the need for a manually curated reference or manual calibration of view rejection. Extensive experiments across multiple datasets demonstrate high clean-view retention and distractor rejection rates, leading to reliable 3D reconstruction from uncurated views.
