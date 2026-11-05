---
title: "Quo Vadis, Driving Scene Reconstruction? Occlusion-Aware Gaussian Densification"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06273"
tags: ["OccSplat", "遮挡补全", "3D高斯"]
---

# Quo Vadis, Driving Scene Reconstruction? Occlusion-Aware Gaussian Densification

提出OccSplat前馈框架，用遮挡感知高斯增密在3D表示中补全驾驶场景缺失几何。

[阅读原文](https://arxiv.org/abs/2611.06273)

## 内容

arXiv:2611.06273v1 Announce Type: cross
Abstract: While recent feed-forward 3D Gaussian Splatting methods enable efficient driving-scene reconstruction from surround-view images, their reliance on a single observation fundamentally hinders novel-view synthesis. Regions occluded in the input can become visible from novel viewpoints, leaving the reconstructed Gaussians under-constrained and incomplete. Moving beyond image-space inpainting for rendered views, we introduce OccSplat, a feed-forward framework whose core contribution is Occlusion-Aware Gaussian Densification, explicitly targeting missing scene geometry rather than missing pixels. By predicting new Gaussian primitives for unsupported regions, OccSplat completes the scene directly in the 3D representation. Specifically, OccSplat first identifies occluded regions that lack Gaussian support through Gaussian Occlusion Mapping. Gaussian Occlusion Completion then generates new primitives for these regions. The predicted primitives are integrated into the original representation to improve novel-view synthesis while retaining feed-forward inference without per-scene optimization. Experiments on the nuScenes benchmark demonstrate that OccSplat improves on the compared methods and yields particularly large gains in occluded regions, leading to more accurate and visually coherent driving-scene reconstruction.
