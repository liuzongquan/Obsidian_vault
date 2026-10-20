---
title: "Drive2Gauss: FeedForward 4D Gaussian Reconstruction from Multimodal Generative Driving Videos"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26585"
tags: ["Drive2Gauss", "4D高斯重建", "驾驶视频生成"]
---

# Drive2Gauss: FeedForward 4D Gaussian Reconstruction from Multimodal Generative Driving Videos

论文提出Drive2Gauss前馈框架，将生成的多模态驾驶视频转换为动态4D高斯场景，nuScenes上FID 6.38、PSNR 29.91dB。

[阅读原文](https://arxiv.org/abs/2610.26585)

## 内容

arXiv:2610.26585v1 Announce Type: new
Abstract: Generating reusable driving environments requires both controllable future observations and an explicit representation that supports rendering from different viewpoints, yet existing methods still recover explicit scenes from generated RGB videos through optimization for each sequence. To overcome these limitations, we present Drive2Gauss, a feedforward framework that converts jointly generated RGB, metric depth, and dynamic flow into dynamic 4D Gaussian scenes. A Multimodal Video Generator predicts the three modalities from reference multiview images and future control signals. Furthermore, we introduce a Gaussian Query Decoder that uses depth to initialize sparse 3D queries and flow to associate the queries across time, and integrates appearance information through spatiotemporal feature aggregation and iterative query refinement. The reconstruction stage operates in a single feedforward pass without optimization for each scene. Extensive results on nuScenes demonstrate that our approach attains an FID of 6.38 and an FVD of 12.43 for future RGB generation, a PSNR of 29.91 dB when reconstructing its generated observations, and supports both direct rendering under lateral camera shifts and downstream video fixing. Code and more visualizations are available at https://zttt04. github.io/Drive2Gauss\_page/.
