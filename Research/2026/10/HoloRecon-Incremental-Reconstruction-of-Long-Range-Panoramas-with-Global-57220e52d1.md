---
title: "HoloRecon: Incremental Reconstruction of Long-Range Panoramas with Global Consistency"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.36876"
tags: ["HoloRecon", "全景重建", "全局一致性"]
---

# HoloRecon: Incremental Reconstruction of Long-Range Panoramas with Global Consistency

提出HoloRecon耦合ORB稀疏全景建图与前馈局部重建，用预测深度验证长程匹配。

[阅读原文](https://arxiv.org/abs/2610.36876)

## 内容

arXiv:2610.36876v1 Announce Type: new
Abstract: Long-sequence panoramic reconstruction requires detailed scene geometry and globally consistent camera poses across distant revisits. Panoramic SLAM and incremental SfM rely on feature correspondences, but repeated, similar structures and small partial overlap make reliable long-range connections difficult to establish, leaving accumulated drift unresolved. Feed-forward models offer detailed local geometry, but their high computational costs limit inference window size, necessitating additional constraints for global consistency. This motivates combining continuous feature-based tracking and sparse mapping with rapid, high-quality local reconstruction from feed-forward models to achieve accurate localization and globally consistent dense mapping over long sequences. We therefore propose a panoramic reconstruction framework that couples an ORB-based sparse panoramic mapping frontend with a fine-tuned feed-forward model. Our key insight is that predicted local geometry enables 3D verification of feature matches across distant revisits, yielding long-range camera constraints even between regions. We calibrate predicted depths with sparse landmarks and use verified connections to optimize the global pose graph, updating dense geometry with the corrected camera poses. We also introduce PanoRecon, a seven-scene benchmark with repetitive architecture, large and small loops, and reference camera poses and LiDAR geometry for evaluating global consistency. Our method achieves the lowest mean absolute trajectory error and high F-1 Score among the evaluated methods. Project Page:https://zhuoxiaoli.github.io/HoloRecon\_page/
