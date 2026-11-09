---
title: "FIND: Frequency Invariance Disentanglement for Test-Time Adaptation in LiDAR 3D Detection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09170"
tags: ["FIND", "LiDAR检测", "测试时适应"]
---

# FIND: Frequency Invariance Disentanglement for Test-Time Adaptation in LiDAR 3D Detection

提出FIND，在频域解耦域不变内容与干扰，提升LiDAR 3D检测的测试时适应性能。

[阅读原文](https://arxiv.org/abs/2611.09170)

## 内容

arXiv:2611.09170v1 Announce Type: cross
Abstract: LiDAR-based 3D Object Detection (L3OD) is a fundamental 3D perception task, yet its performance is often compromised by domain shifts arising from diverse sensor configurations and environmental conditions. Existing Test-Time Adaptation (TTA) methods primarily leverage self-supervision in the spatial domain, yet they frequently confound semantic content with domain style due to the sparse, non-Euclidean nature of point clouds. To overcome this limitation, we propose FIND (Frequency INvariance Disentanglement), a novel TTA framework that precisely disentangles domain-invariant content from domain-specific interference within the frequency domain. Our methodology utilizes B-Spline fitting to construct locally adaptive filters integrated into a dual-stream architecture: an Invariant Stream extracts robust features to guide pseudo-labeling, while a Specific Stream enforces consistency against domain perturbations. By combining invariance-driven alignment with stability-guided regularization, our approach dynamically extracts robust domain-invariant features while suppressing domain-specific interference. Extensive experiments on cross-dataset adaptation and robust corruption benchmarks demonstrate that FIND significantly outperforms state-of-the-art methods. The source code is publicly available at https://github.com/llldx03/FIND.
