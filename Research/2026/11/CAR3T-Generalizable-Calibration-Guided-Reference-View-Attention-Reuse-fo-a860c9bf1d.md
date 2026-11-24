---
title: "CAR3T: Generalizable Calibration-Guided Reference-View Attention Reuse for Multi-View 3D Transformers"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28591"
tags: ["CAR3T", "多视图3D", "注意力复用"]
---

# CAR3T: Generalizable Calibration-Guided Reference-View Attention Reuse for Multi-View 3D Transformers

提出校准引导参考视图注意力复用，在VGGT等上实现最高1.75倍前向加速。

[阅读原文](https://arxiv.org/abs/2611.28591)

## 内容

arXiv:2611.28591v1 Announce Type: new
Abstract: Feed-forward multi-view 3D reconstruction relies on global attention for cross-view aggregation, but the attention cost grows quadratically with the number of views, making inference increasingly expensive for larger inputs. Existing acceleration methods compress tokens or sparsify attention, potentially losing geometric detail or restricting cross-view aggregation while leaving redundancy among attention outputs underexploited. We observe similar cross-view attention distributions in certain layers, revealing an opportunity to reduce repeated global aggregation through output reuse. However, the layers suitable for reuse vary with the input, and reusing one layer alters the features received by later layers. Similarity at individual layers therefore cannot characterize the combined effect of multiple reuse decisions on output drift. To address these challenges, we propose CAR3T, a training-free framework combining reference-view attention output reuse with offline risk calibration and online dynamic layer selection. Calibration models cumulative reuse risk, while online selection adapts reuse to each input under a calibrated budget. CAR3T retains all input tokens and attends to the keys and values of all views, reducing the core attention computation in selected layers from quadratic to linear. Experiments on VGGT, DA3, and $\pi^3$ show forward speedups up to $1.41\times$ with at most 100 views and $1.75\times$ on longer sequences, with accuracy trade-offs across backbones and datasets.
