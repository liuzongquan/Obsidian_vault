---
title: "LVS: Local View Synthesis from Relative Camera Pose by Reusing Previous Views"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 81
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.12127"
tags: ["LVS", "视图合成", "高斯泼溅"]
---

# LVS: Local View Synthesis from Relative Camera Pose by Reusing Previous Views

提出LVS框架，用相对位姿引导RGB-D图像复用与残差修正，降低局部视图合成延迟。

[阅读原文](https://arxiv.org/abs/2610.12127)

## 内容

arXiv:2610.12127v1 Announce Type: cross
Abstract: Interactive scene exploration requires frequent view updates, although small camera motions preserve much of the visible content. Conventional 3D Gaussian Splatting nevertheless renders each target view, leaving this image overlap unexploited. Reusing rendered images offers an alternative. Geometric warping alone cannot recover newly exposed content and remains sensitive to depth errors. We propose a per-scene framework that replaces repeated scene rendering for nearby views with relative-pose-guided RGB-D image reuse. Geometric warping uses depth and relative pose to transport source content, while a lightweight multiscale network predicts RGB residuals to correct artifacts and infer missing appearance. Cached source features further reduce repeated computation. On GS-render, residual refinement improves PSNR by 0.72~dB over pure warping; evaluations on captured and rendered scenes demonstrate low query latency. This separation of scene rendering from local view updates supports responsive scene exploration, with potential applications in augmented and virtual reality.
