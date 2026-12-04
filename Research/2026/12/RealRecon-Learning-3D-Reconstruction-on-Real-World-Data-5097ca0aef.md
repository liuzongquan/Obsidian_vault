---
title: "RealRecon: Learning 3D Reconstruction on Real-World Data"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.06201"
tags: ["RealRecon", "真实数据3D重建", "场景重建"]
---

# RealRecon: Learning 3D Reconstruction on Real-World Data

提出RealRecon，用合成数据训练的教师补全真实扫描、再训练学生做姿态图像的三维重建，在真实数据集上超越现有场景重建基线。

[阅读原文](https://arxiv.org/abs/2612.06201)

## 内容

arXiv:2612.06201v1 Announce Type: new
Abstract: 3D generative models reconstruct complete and detailed geometry from a handful of images, yet they learn almost exclusively from synthetic data, since real-world captures are incomplete and cannot trivially serve as targets for denoising-based training. We present RealRecon, which facilitates training a scene-level generative 3D reconstruction model on real-world data. A teacher trained on synthetic scenes with simulated scans completes real-world scans. A student is then trained on the completed scenes for 3D reconstruction from posed images, exposing it to real-world images and geometry. RealRecon outperforms state-of-the-art baselines for scene reconstruction on real-world datasets, and its teacher those for scan completion. For appearance, a single texture model generates physically based materials together with an RGB texture that bakes the lighting of the capture. Unlike materials, this texture can be supervised from real images, so that appearance is trained on real-world data too, and it matches the captures more closely than relit materials.
