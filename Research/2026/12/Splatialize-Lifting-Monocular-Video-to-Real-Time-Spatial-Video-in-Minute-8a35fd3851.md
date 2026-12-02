---
title: "Splatialize: Lifting Monocular Video to Real-Time Spatial Video in Minutes"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01512"
tags: ["Splatialize", "4D高斯", "空间视频"]
---

# Splatialize: Lifting Monocular Video to Real-Time Spatial Video in Minutes

提出免训练免位姿方法Splatialize，将单目针孔或360视频在数分钟内提升为4D高斯表征，支持VR头显80 FPS以上立体回放。

[阅读原文](https://arxiv.org/abs/2612.01512)

## 内容

arXiv:2612.01512v1 Announce Type: new
Abstract: Head-mounted displays let viewers move their heads inside a recorded scene, yet most videos are monocular and offer no motion parallax. We present Splatialize, a training-free and pose-free method that lifts a monocular pinhole or 360-degree video of any length to a 4D Gaussian representation for limited 6-DOF viewing in minutes, and plays it back in stereo at headset resolution in real time. A feed-forward Gaussian predictor runs only on keyframes, every Gaussian then follows a trajectory obtained by chaining dense optical flow between keyframes and compressed into a low-rank basis. A depth-consistency correction moves every Gaussian by a global scale and a smooth, bounded field, so that independent monocular predictions agree across frames. To evaluate monocular 360-degree video quantitatively, we introduce Synth360, a synthetic dataset with ground-truth views at nearby viewpoints. Experiments on pinhole and panoramic benchmarks show that our method delivers higher visual quality than existing approaches, while running orders of magnitude faster than per-scene optimization and supporting stereo rendering on VR headsets at over 80 FPS.
