---
title: "BayesCrop: Real-Time Probabilistic Multi-Crop Video Reframing"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09100"
tags: ["BayesCrop", "视频重构图", "混合高斯"]
---

# BayesCrop: Real-Time Probabilistic Multi-Crop Video Reframing

BayesCrop用高斯混合建模裁剪偏好并锚帧传播轨迹，输出多候选构图且达112 FPS实时。

[阅读原文](https://arxiv.org/abs/2611.09100)

## 内容

arXiv:2611.09100v1 Announce Type: new
Abstract: Automatic video reframing is increasingly important for adapting landscape content to heterogeneous display formats. Existing methods typically predict a single deterministic crop, despite the subjective nature of reframing and the presence of multiple plausible regions of interest. We present \textbf{BayesCrop}, a real-time probabilistic framework for multi-crop video reframing. BayesCrop represents crop preferences using a two-component spatially isotropic Gaussian mixture over crop position and scale. Each component defines a representative reframing mode together with its local uncertainty, enabling both dual-view prediction and sampling of additional plausible crop candidates. For efficient video processing, we introduce an anchor-and-propagate strategy that performs neural prediction only on sparse anchor frames and propagates crop trajectories using motion vectors available from the compressed video bitstream. The resulting trajectories can be combined into a single output using a lightweight periodic view-switching strategy. Experiments on LIVE-YT-MC, LIVE-YT-VC++, and a multi-target long-video benchmark demonstrate competitive single-output localization, high multi-crop reference coverage, diverse yet coherent crop hypotheses, and stable perceptual quality. BayesCrop achieves real-time throughput of 112 FPS at the default operating point, while sampling from the learned distributions further improves reference coverage beyond the two representative crop means.
