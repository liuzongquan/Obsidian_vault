---
title: "D4GS: Efficient Gaussian Splatting SLAM with Depth Priors"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.36853"
tags: ["D4GS", "高斯泼溅SLAM", "深度先验"]
---

# D4GS: Efficient Gaussian Splatting SLAM with Depth Priors

结合冻结深度模型作为虚拟RGB-D传感器与显式几何位姿求解，单张4090上超10FPS的高斯泼溅SLAM。

[阅读原文](https://arxiv.org/abs/2610.36853)

## 内容

arXiv:2610.36853v2 Announce Type: replace
Abstract: Achieving high-quality reconstruction and responsive camera tracking remains challenging for monocular RGB Gaussian splatting SLAM under a limited optimization budget. We present an online system that addresses this challenge by combining learned geometric priors with explicit geometric camera tracking, which efficiently performs camera tracking while maintaining the map to keep the predicted depth scale consistent. A frozen depth model serves as a virtual RGB-D sensor, providing depth estimation from monocular video. An explicit geometric solver then estimates camera pose through feature reprojection, and a streaming Gaussian mapper integrates the resulting observations into a dense scene representation. Extensive experiments on indoor and outdoor datasets show that our method significantly improves reconstruction quality over existing approaches, achieving over 10 FPS on a single RTX 4090 and delivering almost twice the throughput of the evaluated fastest prior SLAM systems on the 7-Scenes dataset.
