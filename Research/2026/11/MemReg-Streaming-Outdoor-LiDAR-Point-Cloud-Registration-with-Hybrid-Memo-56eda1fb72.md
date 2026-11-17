---
title: "MemReg: Streaming Outdoor LiDAR Point Cloud Registration with Hybrid Memory Buffers"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.12624"
tags: ["MemReg", "LiDAR配准", "记忆缓冲"]
---

# MemReg: Streaming Outdoor LiDAR Point Cloud Registration with Hybrid Memory Buffers

MemReg用隐式特征与显式位姿双记忆缓冲做流式多帧LiDAR配准，三个数据集达SOTA。

[阅读原文](https://arxiv.org/abs/2610.12624)

## 内容

arXiv:2610.12624v2 Announce Type: replace
Abstract: Prior outdoor LiDAR registration works are commonly limited by the pair-wise input paradigm, which neglects temporal correlations inherent within streaming sequences. In this paper, we propose a novel multi-frame outdoor point cloud registration network for streaming LiDAR scans enhanced with pose-related memory buffers. The key observation is that long-term temporal LiDAR sequences can provide rich global contextual information to complete sparse measurements, filter outliers, and address low-overlap problems, thereby boosting registration performance. Specifically, two hybrid memory buffers are designed, including an implicit memory feature buffer and an explicit memory pose buffer, to store and dynamically update pose-related temporal features. Moreover, a novel dynamic history weighting module is developed to adaptively fuse current and history pose-related features. Extensive experiments on three outdoor datasets, including KITTI, nuScenes, and Apollo-Southbay, demonstrate state-of-the-art performance of MemReg, surpassing all previous pair-wise methods and also multi-frame SLAM systems. Our method also generalizes surprisingly well to multiview indoor registration scenarios with rather competitive performance on 3DMatch, 3DLoMatch, and ScanNet. Code will be released at https://github.com/IRMVLab/MemReg.
