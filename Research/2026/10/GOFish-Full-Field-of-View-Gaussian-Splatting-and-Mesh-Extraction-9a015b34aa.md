---
title: "GOFish: Full Field-of-View Gaussian Splatting and Mesh Extraction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.37818"
tags: ["GOFish", "鱼眼高斯溅射", "网格提取"]
---

# GOFish: Full Field-of-View Gaussian Splatting and Mesh Extraction

首个直接在鱼眼图像上训练的高斯溅射表面重建方法，可渲染超180度视场并提取对齐网格。

[阅读原文](https://arxiv.org/abs/2610.37818)

## 内容

arXiv:2610.37818v1 Announce Type: new
Abstract: Robots, autonomous vehicles, and consumer 360{\deg} cameras use fisheye lenses for wide fields of view (FoVs). Simulation-ready digital twins require photorealistic rendering across the full FoV and an aligned collision mesh. However, prior fisheye Gaussian Splatting methods only rasterize up to 180{\deg} and do not produce meshes, while Gaussian surface reconstruction methods assume pinhole training images. We present GOFish, the first 3D Gaussian Splatting surface reconstruction method to train directly on fisheye images, rasterize FoVs beyond 180{\deg}, and extract an aligned mesh from the same scene. Calibrated densification recovers the surface across the entire FoV, while Calibrated Mip Filtering and Wide-Angle Appearance Modeling keep pixel blur and lens falloff out of the scene and mesh. Across the 200{\deg} FIORD and 205{\deg} FullCircle benchmarks, GOFish improves PSNR over the best prior method by 2.28 and 1.97 dB, respectively. It also outperforms fisheye rendering baselines within their own FoVs and achieves the highest mesh F-score on FIORD and the main ScanNet++ set. Together, the Gaussian scene and mesh form a LiDAR-free, simulation-ready digital twin that renders in real time, ray traces the full FoV, and provides collision geometry.
