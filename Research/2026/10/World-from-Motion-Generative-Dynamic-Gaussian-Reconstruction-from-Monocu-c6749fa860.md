---
title: "World from Motion: Generative Dynamic Gaussian Reconstruction from Monocular Video"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.01202"
tags: ["运动重建世界", "4D重建", "动态高斯"]
---

# World from Motion: Generative Dynamic Gaussian Reconstruction from Monocular Video

提出World from Motion从单目视频生成可自由渲染动态3D高斯，利用视频模型补全新视角与运动，刷新4D重建SOTA。

[阅读原文](https://arxiv.org/abs/2607.01202)

## 内容

arXiv:2607.01202v2 Announce Type: replace-cross
Abstract: We present World from Motion, a method for generating freely renderable dynamic 3D Gaussian representations from monocular videos. Our approach conditions a video model on dense, pixel-aligned renderings that encode appearance, geometry, and 3D scene motion along both input and target camera trajectories to correct rendering artifacts and fill in missing regions from an initial reconstruction. To train this model, we construct a dataset of aligned multiview video pairs and dynamic 3DGS representations, with simulated artifacts characteristic of monocular reconstruction. At test time, we distill the model's generations, including newly observed regions and motions, back into a single consistent, high-quality dynamic 3DGS, improving both novel-view synthesis and the underlying 3D motion. Our method sets a new state of the art in 4D reconstruction and seamlessly generalizes to in-the-wild videos with large viewpoint changes and dynamic motions.
