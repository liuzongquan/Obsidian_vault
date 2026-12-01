---
title: "DriveWild3R: Feedforward Transient Removal and Compact Reconstruction of Multi-Traversal Driving Data"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39071"
tags: ["DriveWild3R", "瞬态移除", "多趟驾驶数据"]
---

# DriveWild3R: Feedforward Transient Removal and Compact Reconstruction of Multi-Traversal Driving Data

提出DriveWild3R前馈框架，从多趟驾驶数据重建无瞬态共享场景并支持可控光照，交通区域PSNR提升3.9dB。

[阅读原文](https://arxiv.org/abs/2611.39071)

## 内容

arXiv:2611.39071v1 Announce Type: new
Abstract: Multi-traversal drives observe the same road block under changing traffic and lighting, offering more observations from various viewpoints compared to single-traversal data. Existing feedforward 3D Gaussian Splatting approaches reconstruct a scene within seconds, yet on such data they either reproduce the transient vehicles in their input views or bake them into the scene as ghosting artifacts. We present DriveWild3R, a feedforward framework that reconstructs a shared, transient-free scene with controllable lighting from multi-traversal driving data. We first augment the feedforward predictor with a mask head that explicitly identifies transient objects, and with an entropy-aware sampling strategy that substantially reduces redundant Gaussians. We then introduce a lighting branch that combines per-image lighting embeddings with per-Gaussian features to transfer the color pattern of an arbitrary target image. To further improve reconstruction quality, a two-stage recurrent refiner corrects first the geometry and then the appearance of the initial prediction. To evaluate reconstruction quality and transient removal directly, we curate DriveWild3R-Bench, a simulated benchmark with traffic-free ground truth under diverse lighting and weather conditions, on which DriveWild3R outperforms the strongest feedforward baseline by 3.9 dB PSNR on traffic regions. On the real-world MTGS and Ithaca365 datasets, DriveWild3R achieves the lowest LPIPS and highest PSNR. Project page, code, models, and DriveWild3R-Bench: https://drivewild3r.github.io
