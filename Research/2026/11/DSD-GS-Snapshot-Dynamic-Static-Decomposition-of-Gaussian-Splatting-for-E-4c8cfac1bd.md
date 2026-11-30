---
title: "DSD-GS: Snapshot Dynamic-Static Decomposition of Gaussian Splatting for Efficient Dynamic Scene Reconstruction and Fast Rendering"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.30863"
tags: ["DSD-GS", "高斯泼溅", "动静分解"]
---

# DSD-GS: Snapshot Dynamic-Static Decomposition of Gaussian Splatting for Efficient Dynamic Scene Reconstruction and Fast Rendering

提出快照式动静分解框架DSD-GS，重建加速3-4倍、渲染加速4-5倍且质量相当。

[阅读原文](https://arxiv.org/abs/2605.30863)

## 内容

arXiv:2605.30863v2 Announce Type: replace
Abstract: Dynamic Gaussian splatting reconstructs multi-view dynamic scenes with high fidelity, but its cost limits AR/VR and edge applications. Existing dynamic-static decomposition methods jointly optimize geometry and motion, repeatedly rendering and updating static Gaussians. We propose DSD-GS, a snapshot dynamic-static decomposition framework that learns scene geometry before motion, freezes static Gaussians before dynamic optimization, and caches their rendering. Subsequent training and rendering thus process only dynamic Gaussians. Bidirectional Label Correction, Keyframe Propagation, and Emergent-Content Seeding address labeling errors and content emerging after the first frame. To further reduce dynamic rendering cost, we propose Render-Cost Regularization, as we observe that it is governed by the tile coverage and visible duration of Gaussians rather than their number. Finally, feed-forward Gaussian splatting can replace COLMAP but predicts inaccurate depth. Prior work removes such Gaussians, whereas our Multi-View Ray Relocation corrects their depth. On Neural 3D and Technicolor, DSD-GS accelerates reconstruction by 3-4x and rendering by 4-5x on an RTX 5090 and about 8x on a Jetson AGX Orin compared with STG, while achieving comparable quality.
