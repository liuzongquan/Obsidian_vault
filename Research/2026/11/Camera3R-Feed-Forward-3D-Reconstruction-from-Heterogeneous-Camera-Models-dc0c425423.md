---
title: "Camera3R: Feed-Forward 3D Reconstruction from Heterogeneous Camera Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.13453"
tags: ["Camera3R", "3D重建", "非透视相机"]
---

# Camera3R: Feed-Forward 3D Reconstruction from Heterogeneous Camera Models

提出Camera3R用低秩适配把透视预训练3D重建网络扩展到非透视相机，仅增0.5%参数、训练不足一天。

[阅读原文](https://arxiv.org/abs/2611.13453)

## 内容

arXiv:2611.13453v1 Announce Type: new
Abstract: Feed-forward 3D reconstruction (3R) from unconstrained multi-view images has recently emerged as a prominent research direction in 3D computer vision. Various foundational reconstruction models have been proposed with different architectures and reconstruction paradigms. Despite being trained on large-scale perspective datasets with substantial computational resources, these models generally struggle to generalize to non-perspective images. This limitation hinders their deployment in applications involving arbitrary, unknown, and potentially heterogeneous camera models. To build on the capabilities of existing reconstruction models with minimal retraining, we propose Camera3R, a low-rank adaptation framework that efficiently extends perspective-pretrained 3R networks to any other camera models. Extensive experiments demonstrate that, with only 0.5% additional parameters and less than a day of training, Camera3R adapts a foundational 3D reconstruction model to non-perspective cameras while fully preserving its original performance on perspective inputs. Code is available at https://github.com/android-xr/camera3r.
