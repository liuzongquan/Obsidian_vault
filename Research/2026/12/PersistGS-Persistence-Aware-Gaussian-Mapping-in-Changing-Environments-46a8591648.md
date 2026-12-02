---
title: "PersistGS: Persistence-Aware Gaussian Mapping in Changing Environments"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01364"
tags: ["PersistGS", "高斯建图", "动态环境"]
---

# PersistGS: Persistence-Aware Gaussian Mapping in Changing Environments

提出PersistGS统一高斯建图框架，用变化感知的自适应更新区分瞬态扰动与持久场景变化，并发布FluxScene数据集。

[阅读原文](https://arxiv.org/abs/2612.01364)

## 内容

arXiv:2612.01364v1 Announce Type: new
Abstract: Recent 3D Gaussian Splatting methods have begun to reconstruct dynamic environments, but they still struggle with transient dynamic disturbances and persistent scene changes. To address this gap, we propose \textbf{PersistGS}, the first unified Gaussian mapping framework that jointly handles both types of scene variations via variation-aware adaptive Gaussian updates. PersistGS detects change and motion from continuous RGB-D frames to distinguish transient disturbances from persistent scene changes. Guided by the detection results, it adaptively updates the Gaussian map by replacing outdated Gaussians in persistent change areas. An offline refinement further fuses valid multi-frame observations to improve reconstruction quality. Furthermore, we introduce FluxScene, a dataset for 3D mapping in complex dynamic environments. Unlike existing datasets, it provides clean ground truth of the latest static scene for RGB-D sequences with both variation types, including synthetic and real-world data. Experiments show that PersistGS achieves state-of-the-art accuracy and mapping efficiency while maintaining an up-to-date Gaussian map. The project page is available at https://github.com/guofan98/PersistGS
