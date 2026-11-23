---
title: "Any3R: Feedforward 3D Reconstruction from Any Camera Type"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.36150"
tags: ["Any3R", "任意相机", "前馈3D重建"]
---

# Any3R: Feedforward 3D Reconstruction from Any Camera Type

提出Any3R，以角度坐标位置编码和立体角加权，使同一前馈模型无需按镜头重训即可重建多种中心相机图像。

[阅读原文](https://arxiv.org/abs/2610.36150)

## 内容

arXiv:2610.36150v2 Announce Type: replace
Abstract: Geometry foundation models recover camera poses and dense scene geometry from multiple images using feed-forward networks, but are typically designed for pinhole cameras. This assumption is embedded in the backbone itself: positional encoding locates each patch by its pixel index and the training loss weights every pixel equally, so both treat image coordinates as if they fixed the viewing direction in 3D space, which holds only for pinhole cameras. We condition both on the dense ray field, which maps each pixel to its 3D viewing direction and represents any central camera regardless of its projection model. $\textit{Angular coordinates}$ use the viewing direction of each patch for positional encoding, and $\textit{solid-angle weighting}$ scales the point loss by the angular area covered by each pixel. Together, they allow the same encoding and supervision to be used across different camera models. $\textbf{Any3R}$ is therefore a feed-forward model that reconstructs from any mix of central cameras without lens-specific retraining. On a benchmark of eight central cameras across three datasets, where every method reconstructs with its own predicted camera poses, it is the most consistently accurate method. $\textbf{Any3R}$ enables 3D reconstruction from crowdsourced and archival image collections containing diverse camera types. Project page: https://jingong-chen.github.io/Any3R/
