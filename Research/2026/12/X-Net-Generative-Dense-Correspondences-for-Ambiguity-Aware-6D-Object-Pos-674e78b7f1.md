---
title: "X-Net: Generative Dense Correspondences for Ambiguity-Aware 6D Object Pose Distributions"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05910"
tags: ["X-Net", "6D位姿", "稠密对应"]
---

# X-Net: Generative Dense Correspondences for Ambiguity-Aware 6D Object Pose Distributions

提出X-Net生成稠密表面坐标图分布，通过PnP采样恢复歧义下6D物体位姿分布。

[阅读原文](https://arxiv.org/abs/2612.05910)

## 内容

arXiv:2612.05910v1 Announce Type: new
Abstract: Estimating 6D object poses from a single RGB image is inherently ambiguous under geometric symmetry, partial occlusion, or unobservable features. While state-of-the-art pose estimators deliver high precision on standard benchmarks, they predict a single hypothesis, rely on explicit symmetry annotations during training, and commit to one pose when key features are unobservable. Conversely, multi-modal distribution models offer high recall but suffer from low precision. We present X-Net, a generative network for model-based 6D pose estimation from RGB images that bridges this gap. Rather than modeling each pixel's correspondences independently or operating directly in SE(3), X-Net learns a joint distribution over complete dense surface-coordinate maps and object masks. Each sample, a correspondence hypothesis over all pixels, is mapped to a pose via Perspective-n-Point (PnP), allowing repeated sampling to naturally recover the underlying pose distribution without explicit symmetry supervision during training. On BOP-Distrib's per-image ground truth for T-LESS, X-Net's single-pose variant ranks first among RGB methods, and its sample set reaches higher precision than other distribution methods while maintaining competitive recall. Across the seven BOP-core datasets, X-Net achieves the best mean Average Recall (AR) among PBR-trained RGB methods, with and without depth refinement. Project page: https://sebastian-jung.github.io/x-net/
