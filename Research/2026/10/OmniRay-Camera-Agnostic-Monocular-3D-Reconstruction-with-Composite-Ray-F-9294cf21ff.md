---
title: "OmniRay: Camera-Agnostic Monocular 3D Reconstruction with Composite Ray Fields"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31645"
tags: ["OmniRay", "复合射线场", "单目重建"]
---

# OmniRay: Camera-Agnostic Monocular 3D Reconstruction with Composite Ray Fields

提出OmniRay以径向基、球谐残差与自由残差复合射线场，实现免相机参数的单目3D重建。

[阅读原文](https://arxiv.org/abs/2610.31645)

## 内容

arXiv:2610.31645v1 Announce Type: new
Abstract: Monocular models recover 3D geometry from a single image in one pass, but most assume a pinhole camera and produce distorted geometry on the wide-angle imagery produced by fisheye and panoramic lenses. Camera-aware models remove this assumption by predicting a per-pixel ray field. However, they represent different camera geometries using a single fixed basis to capture both the overall camera projection and its finer variations. We argue that camera geometry can be viewed as having a hierarchy of complexity for representing rays. We present OmniRay, a feed-forward model whose Ray Module is composed of three components: a monotone radial base that captures radially symmetric structure, a spherical-harmonic residual for smooth deviations from it, and a free-form residual for remaining local variation. These components are composed as successive rotations on the sphere, allowing the representation to accommodate diverse camera geometries. Given a single image, OmniRay predicts a ray direction and an up-to-scale radial distance for every pixel, from which a 3D point cloud is recovered without needing camera information at inference time. Extensive experiments across different camera configurations demonstrate that OmniRay establishes a new state-of-the-art in camera-agnostic monocular 3D reconstruction.
