---
title: "LiteGS: A High-Performance Framework to Train 3DGS in Subminutes via System and Algorithm Codesign"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2503.01199"
tags: ["LiteGS", "3DGS加速", "亚分钟训练"]
---

# LiteGS: A High-Performance Framework to Train 3DGS in Subminutes via System and Algorithm Codesign

提出系统与算法协同设计的3DGS训练框架LiteGS，较3DGS-MCMC加速至少10倍并将训练压缩至亚分钟级。

[阅读原文](https://arxiv.org/abs/2503.01199)

## 内容

arXiv:2503.01199v4 Announce Type: replace
Abstract: While 3D Gaussian Splatting (3DGS) has revolutionized novel view synthesis with its photorealistic and real-time rendering, its lengthy training process remains a critical bottleneck. Existing acceleration methods largely treat algorithm design and system optimization in isolation, failing to fully unleash hardware potential. To systematically address this, we propose LiteGS, a high-performance framework driven by a fundamental system-algorithm codesign. At the GPU and data layers, LiteGS introduces a warp-based rasterization paradigm and a Cluster-Cull-Compact pipeline, fundamentally resolving data conflicts and spatial locality issues. Empowered by this robust backend, we introduce a variance-guided densification metric at the algorithm layer to accurately identify under-reconstructed regions. This powerful synergy establishes a new state-of-the-art: LiteGS consistently achieves the highest rendering quality and the fastest training speed across all parameter scales. Extensive evaluations demonstrate our milestone performance. Compared to the high-quality SOTA (3DGS-MCMC), LiteGS achieves at least a $10\times$ speedup while matching or exceeding its fidelity. Furthermore, by unlocking a "space-for-time" aggressive densification strategy, LiteGS successfully compresses the training time to the sub-minute level on RTX 3090 (further to about 30 seconds on RTX 4090) while securing rendering quality comparable to the original 3DGS.
