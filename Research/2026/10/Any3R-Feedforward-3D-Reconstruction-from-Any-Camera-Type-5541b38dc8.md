---
title: "Any3R: Feedforward 3D Reconstruction from Any Camera Type"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 85
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.36150"
tags: ["Any3R", "3D重建", "任意相机"]
---

# Any3R: Feedforward 3D Reconstruction from Any Camera Type

提出Any3R用稠密射线场条件化位置编码与损失，实现任意中央相机前馈3D重建。

[阅读原文](https://arxiv.org/abs/2610.36150)

## 内容

arXiv:2610.36150v1 Announce Type: new
Abstract: Geometry foundation models recover camera poses and dense geometry from a set of images with a feed-forward network, but they expect pinhole images. That assumption is inside the backbone too: the positional encoding and the training loss both bind an image position to a direction in space, and both depend on the lens. We condition both on the dense ray field, the unit direction through every pixel, which describes any central camera without a lens type, distortion coefficients or a bound on field of view. Angular coordinates give the rotary encoding the measured ray angle of each patch, evaluated per view, and solid-angle weighting scales the point loss by the area each pixel covers on the sphere, so neither the encoding nor the supervision depends on the lens. Any3R is therefore a feed-forward model that takes any central camera, and is robust to mixing many camera types per scene, with no retraining per lens. On a benchmark of thirteen central cameras across three datasets, where every method reconstructs with its own predicted camera poses, it is the most consistently accurate method. Any3R enables scalable 3D reconstruction from heterogeneous crowdsourced and archival imagery collections sourced across diverse camera types. Project page: https://jingong-chen.github.io/Any3R/
