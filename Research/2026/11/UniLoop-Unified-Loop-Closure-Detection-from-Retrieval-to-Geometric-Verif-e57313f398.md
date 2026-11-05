---
title: "UniLoop: Unified Loop Closure Detection from Retrieval to Geometric Verification and Relative Pose Estimation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06378"
tags: ["UniLoop", "回环检测", "位姿估计"]
---

# UniLoop: Unified Loop Closure Detection from Retrieval to Geometric Verification and Relative Pose Estimation

提出UniLoop复用几何基座模型分层表示统一检索、验证与相对位姿估计，MSLS Recall@10达96.6。

[阅读原文](https://arxiv.org/abs/2611.06378)

## 内容

arXiv:2611.06378v1 Announce Type: cross
Abstract: Loop closure detection conventionally cascades separate models for global retrieval, geometric verification, and relative pose estimation, leading to redundant computation and disconnected visual representations. We propose UniLoop, a unified framework that reuses the hierarchical representations of the pretrained geometric foundation model throughout this pipeline. A shared image encoder produces features for compact global descriptors; the same features are passed to the cross-view decoder for pairwise verification; and the original geometric predictions provide relative camera constraints for pose-graph optimization. Experiments on place recognition, loop verification, and relative pose estimation show that UniLoop improves loop-closure robustness and accuracy while reducing redundant backbone computation relative to modular pipelines. UniLoop achieves the best Recall@10 on MSLS (96.6) and Pitts30k (99.3) among the compared methods, while its verification branch reaches 95.63 AP and 96.29 ROC-AUC, surpassing the existing geometric verification baselines.
