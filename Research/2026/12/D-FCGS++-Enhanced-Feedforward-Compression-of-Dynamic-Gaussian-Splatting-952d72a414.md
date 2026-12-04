---
title: "D-FCGS++: Enhanced Feedforward Compression of Dynamic Gaussian Splatting for Streamable Free-Viewpoint Videos"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04449"
tags: ["D-FCGS++", "动态高斯压缩", "自由视角视频"]
---

# D-FCGS++: Enhanced Feedforward Compression of Dynamic Gaussian Splatting for Streamable Free-Viewpoint Videos

提出免优化的前馈动态3DGS压缩框架D-FCGS++，几何与外观解耦、P帧用神经自编码器预测压缩，N3V数据集整体存储较3DGStream降17倍。

[阅读原文](https://arxiv.org/abs/2612.04449)

## 内容

arXiv:2612.04449v1 Announce Type: cross
Abstract: Dynamic 3D Gaussian Splatting (3DGS) has emerged as a powerful representation for high-fidelity free-viewpoint video (FVV). However, existing compression approaches tightly couple scene reconstruction with compression, demanding time-consuming, per-scene optimization that precludes zero-shot generalization and hinders scalable streaming. To overcome this limitation, we propose \textbf{D-FCGS++}, a novel feedforward compression framework that enables optimization-free, inter-frame coding for {Gaussian sequences with consistent point counts and point indices.}. Our pipeline systematically organizes dynamic sequences into a Group-of-Frames (GoF) structure and designs dedicated compression tools for the first frame ($I\_0$), key frames ($I\_{key}$), and predictive frames ($P$). To strictly preserve temporal point indexing, we explicitly decouple geometry from appearance during compression. Specifically, spatial position motions are losslessly encoded without neural processing, while dense attribute motions for $P$-frames are predictively compressed using a highly efficient neural autoencoder. Additionally, to gracefully handle emerging complex motions, we introduce an independent residual branch that isolates and merges unaligned new Gaussians just prior to rendering, boosting visual details at negligible cost. Extensive experiments across diverse datasets demonstrate that D-FCGS++ achieves a state-of-the-art rate-distortion trade-off. Notably, it delivers a significant $17\times$ reduction in overall storage on N3V dataset, without per-scene optimization compared to existing method 3DGStream, with isolated $P$-frame compression ratios exceeding $60\times$, all while maintaining comparable high-fidelity rendering. This highly efficient, scene-agnostic paradigm paves the way for practical, real-time streaming of immersive 4D scenes.
