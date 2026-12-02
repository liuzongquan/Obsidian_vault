---
title: "4K4World: Photorealistic Feed-Forward 3D Gaussian Splatting at 4K Resolution"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01299"
tags: ["4K4World", "高斯泼溅", "4K重建"]
---

# 4K4World: Photorealistic Feed-Forward 3D Gaussian Splatting at 4K Resolution

提出4K4World，用稀疏非均匀视锥体素网格与渐进多分辨率特征，从不足10张4K前向图像约2秒重建可4K新视角渲染的高斯场景。

[阅读原文](https://arxiv.org/abs/2612.01299)

## 内容

arXiv:2612.01299v1 Announce Type: new
Abstract: Feed-forward 3D Gaussian Splatting enables fast novel view synthesis, but scaling to a high resolution, like 4K or 2K, remains costly in memory and computation. We present 4K4World, a framework that reconstructs a 3D Gaussian scene for 4K novel-view rendering from fewer than 10 forward-facing 4K images in approximately 2 seconds. We first fuse multi-view observations in a sparse, non-uniform frustum voxel grid, reducing cross-view redundancy while allocating finer cells nearby and coarser cells farther away. We then progressively incorporate 2K and 4K image features into the fixed grid to update the Gaussian prediction and recover fine detail. Finally, a learned refiner uses differences between renderings and input images to update voxel features and correct the Gaussians. Trained only on DL3DV, 4K4World outperforms feed-forward and per-scene optimization baselines in novel-view synthesis quality across six real and synthetic datasets covering indoor and outdoor scenes.
