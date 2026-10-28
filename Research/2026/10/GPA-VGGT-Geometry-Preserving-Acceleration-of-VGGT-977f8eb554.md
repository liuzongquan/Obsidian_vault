---
title: "GPA-VGGT: Geometry-Preserving Acceleration of VGGT"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.37000"
tags: ["GPA-VGGT", "几何模型加速", "免训练"]
---

# GPA-VGGT: Geometry-Preserving Acceleration of VGGT

提出GPA-VGGT免训练加速VGGT，用帧注意力加共享跨帧KV和键值合并，保留99%以上位姿精度。

[阅读原文](https://arxiv.org/abs/2610.37000)

## 内容

arXiv:2610.37000v1 Announce Type: new
Abstract: Feed-forward geometry models such as VGGT recover camera parameters, depth maps, and point maps from one to hundreds of views in a single forward pass, making them powerful backbones for multi-view 3D perception. However, VGGT's global attention is quadratic in the number of frames and dominates end-to-end runtime on long sequences, which has motivated a range of training-free efficiency methods such as token merging. These methods, however, come with a drop in accuracy that makes them hard to use in place of VGGT. We propose GPA-VGGT, a training-free acceleration method that replaces global attention in early blocks with frame attention augmented by a shared cross-frame K/V set. In the remaining blocks, we merge only keys and values while preserving all queries, restore the attention mass of the tokens each merged key represents, and randomly project the matching metric to 128 dimensions to reduce matching cost. Across diverse multi-view geometry tasks, GPA-VGGT provides training-free acceleration at speedups comparable to prior work while preserving the information required for precise geometric estimation, retaining over 99% of VGGT's pose accuracy under AUC@3.
