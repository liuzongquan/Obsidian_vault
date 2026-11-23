---
title: "TrajRealm: A Large-Scale Point Tracking Dataset with Diverse Dynamics"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27136"
tags: ["TrajRealm", "点跟踪数据集", "千万帧"]
---

# TrajRealm: A Large-Scale Point Tracking Dataset with Diverse Dynamics

发布千万帧级合成点跟踪数据集TrajRealm及八类子任务基准，训练后可提升现有跟踪器。

[阅读原文](https://arxiv.org/abs/2611.27136)

## 内容

arXiv:2611.27136v1 Announce Type: new
Abstract: General-purpose point tracking requires large-scale training data with diverse dynamics, yet existing datasets struggle to combine rich dynamic content, accurate scene geometry, and sufficient scale. We introduce TrajRealm, the first public synthetic point-tracking dataset to reach the ten-million-frame scale, constructed from games and embodied simulations. TrajRealm uses the rich environments and motion systems of modern games to capture diverse targets, activities, and interactions across diverse worlds, while embodied simulations add robot manipulation and indoor navigation data. The dataset provides RGB observations, depth, camera parameters, and persistent 2D and 3D point trajectories. These annotations provide precise, geometrically consistent supervision across foreground objects and static environmental surfaces. We also build TrajRealm-Bench with eight subcategories under Interaction and Locomotion to evaluate tracking across diverse scenes. Benchmark evaluations reveal the strengths and limitations of existing trackers in handling complex motion and maintaining long-term point correspondences. Training on TrajRealm improves the performance of existing tracking methods on synthetic and real-world benchmarks.
