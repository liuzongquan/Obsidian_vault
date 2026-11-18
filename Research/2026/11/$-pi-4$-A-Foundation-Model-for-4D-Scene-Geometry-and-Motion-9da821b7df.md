---
title: "$\\pi^4$: A Foundation Model for 4D Scene Geometry and Motion"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 86
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23144"
tags: ["π^4", "4D重建", "点追踪"]
---

# $\pi^4$: A Foundation Model for 4D Scene Geometry and Motion

论文提出π^4统一4D场景基础模型，从单图、无序图像集或视频恢复几何、相机位姿、尺度与2D/3D点追踪，模型约0.5B参数。

[阅读原文](https://arxiv.org/abs/2611.23144)

## 内容

arXiv:2611.23144v1 Announce Type: new
Abstract: $\pi^4$ is a unified foundation model for 4D scene perception. From diverse, uncalibrated RGB observations in the wild---a single image, an unordered collection, or a video sequence---it recovers dense geometry, camera poses, and metric scale, together with 2D/3D point tracks and moving-object masks for multi-image inputs. It couples a geometry branch with a geometry-conditioned motion branch, which predicts image-space correspondences that are lifted into 3D using reconstructed target-view geometry. Across diverse benchmarks, $\pi^4$ achieves the best overall average rank in geometry evaluation, alongside competitive performance in single- and multiview 2D/3D point tracking and moving-object segmentation. With a shared backbone, the full geometry-and-motion system contains approximately 0.5B parameters---less than half the size of most baselines. It produces joint reconstructions and tracks in one forward pass, including large-scale scenes with thousands of input images despite training with contexts of at most 64 views. We further present the data and training recipe underlying these capabilities, together with empirical studies of key design choices. Code and models are available at https://github.com/yyfz/Pi4.
