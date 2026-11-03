---
title: "Image Guided Depth Upsampling using Anisotropic Total Generalized Variation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.03399"
tags: ["深度上采样", "各向异性TGV", "凸优化"]
---

# Image Guided Depth Upsampling using Anisotropic Total Generalized Variation

用高分辨率图像引导的各向异性TGV凸优化做深度图上采样，速度与精度优于对比方法。

[阅读原文](https://arxiv.org/abs/2611.03399)

## 内容

arXiv:2611.03399v1 Announce Type: new
Abstract: In this work we present a novel method for the challenging problem of depth image upsampling. Modern depth cameras such as Kinect or Time of Flight cameras deliver dense, high quality depth measurements but are limited in their lateral resolution. To overcome this limitation we formulate a convex optimization problem using higher order regularization for depth image upsampling. In this optimization an anisotropic diffusion tensor, calculated from a high resolution intensity image, is used to guide the upsampling. We derive a numerical algorithm based on a primaldual formulation that is efficiently parallelized and runs at multiple frames per second. We show that this novel upsampling clearly outperforms state of the art approaches in terms of speed and accuracy on the widely used Middlebury 2007 datasets. Furthermore, we introduce novel datasets with highly accurate groundtruth, which, for the first time, enable to benchmark depth upsampling methods using real sensor data.
