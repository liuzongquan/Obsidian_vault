---
title: "PLANA3R: Zero-shot Metric Planar 3D Reconstruction via Feed-Forward Planar Splatting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2510.18714"
tags: ["PLANA3R", "平面溅射", "无位姿重建"]
---

# PLANA3R: Zero-shot Metric Planar 3D Reconstruction via Feed-Forward Planar Splatting

无位姿两视图输入的米制平面3D重建框架，无需平面标注即可学习平面结构并顺带输出平面分割。

[阅读原文](https://arxiv.org/abs/2510.18714)

## 内容

arXiv:2510.18714v3 Announce Type: replace
Abstract: This paper addresses metric 3D reconstruction of indoor scenes by exploiting their inherent geometric regularities with compact representations. Using planar 3D primitives - a well-suited representation for man-made environments - we introduce PLANA3R, a pose-free framework for metric Planar 3D Reconstruction from unposed two-view images. Our approach employs Vision Transformers to extract a set of sparse planar primitives, estimate relative camera poses, and supervise geometry learning via planar splatting, where gradients are propagated through high-resolution rendered depth and normal maps of primitives. Unlike prior feedforward methods that require 3D plane annotations during training, PLANA3R learns planar 3D structures without explicit plane supervision, enabling scalable training on large-scale stereo datasets using only depth and normal annotations. We validate PLANA3R on multiple indoor-scene datasets with metric supervision and demonstrate strong generalization to out-of-domain indoor environments across diverse tasks under metric evaluation protocols, including 3D surface reconstruction, depth estimation, and relative pose estimation. Furthermore, by formulating with planar 3D representation, our method emerges with the ability for accurate plane segmentation. The project page is available at https://lck666666.github.io/plana3r
