---
title: "Rethinking Object-Centric Representations for Video Dynamics"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.23436"
tags: ["UniSlot", "对象中心", "视频分解"]
---

# Rethinking Object-Centric Representations for Video Dynamics

UniSlot分离物体外观与3D几何位姿，在无监督视频对象分解、跟踪及下游动态预测上达SOTA。

[阅读原文](https://arxiv.org/abs/2606.23436)

## 内容

arXiv:2606.23436v3 Announce Type: replace-cross
Abstract: Learning to decompose videos into persistent objects is a fundamental challenge in unsupervised object-centric representation learning. Despite recent progress, existing methods struggle to simultaneously achieve accurate object segmentation, consistent identities over time, and reliable foreground-background separation. To address these challenges, we introduce UniSlot (Unified Slots), an unsupervised framework for learning robust and disentangled object-centric representations from videos. UniSlot explicitly separates object appearance from its 3D-aware geometric pose in the scene, linking object identity to appearance while leveraging depth to better distinguish objects from their surroundings. UniSlot achieves state-of-the-art performance in unsupervised object-centric video decomposition and tracking across synthetic and real-world benchmarks, yielding substantially tighter object masks and reducing background leakage while preserving object identities. Beyond decomposition and tracking, these improved representations translate directly to downstream object dynamics prediction and visual question answering, enabling more accurate forecasting of future object trajectories and reasoning about object interactions. Code available at https://github.com/AmauryWEI/unislot.
