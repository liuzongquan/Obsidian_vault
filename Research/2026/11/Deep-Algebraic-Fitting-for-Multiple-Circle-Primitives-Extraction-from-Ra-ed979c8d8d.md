---
title: "Deep Algebraic Fitting for Multiple Circle Primitives Extraction from Raw Point Clouds"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2204.00920"
tags: ["Circle-Net", "点云", "圆提取"]
---

# Deep Algebraic Fitting for Multiple Circle Primitives Extraction from Raw Point Clouds

提出Circle-Net，联合学习圆边界点检测与加权代数拟合，从原始点云提取多圆基元。

[阅读原文](https://arxiv.org/abs/2204.00920)

## 内容

arXiv:2204.00920v2 Announce Type: replace
Abstract: The shape of circle is one of fundamental geometric primitives of man-made engineering objects. Thus, extraction of circles from scanned point clouds is a quite important task in 3D geometry data processing. However, existing circle extraction methods either are sensitive to the quality of raw point clouds when classifying circle-boundary points, or require well-designed fitting functions when regressing circle parameters. To relieve the challenges, we propose an end-to-end Point Cloud Circle Algebraic Fitting Network (Circle-Net) based on a synergy of deep circle-boundary point feature learning and weighted algebraic fitting. First, we design a circle-boundary learning module, which considers local and global neighboring contexts of each point, to detect all potential circle-boundary points. Second, we develop a deep feature based circle parameter learning module for weighted algebraic fitting, without designing any weight metric, to avoid the influence of outliers during fitting. Unlike most of the cutting-edge circle extraction wisdoms, the proposed classification-and-fitting modules are originally co-trained with a comprehensive loss to enhance the quality of extracted circles.Comparisons on the established dataset and real-scanned point clouds exhibit clear improvements of Circle-Net over SOTAs in terms of both noise-robustness and extraction accuracy. We will release our code, model, and data for both training and evaluation on GitHub upon publication.
