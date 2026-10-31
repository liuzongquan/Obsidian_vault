---
title: "Learning Motion-Expressive 4D Gaussian Representations from Monocular Videos with Flow Splatting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.29976"
tags: ["4D高斯", "单目视频", "光流泼溅"]
---

# Learning Motion-Expressive 4D Gaussian Representations from Monocular Videos with Flow Splatting

提出带时变均值与协方差的4D高斯表示及光流泼溅，实现单目视频动态场景重建。

[阅读原文](https://arxiv.org/abs/2606.29976)

## 内容

arXiv:2606.29976v2 Announce Type: replace
Abstract: Reconstructing dynamic 3D scenes from monocular videos remains challenging because limited observations provide insufficient motion constraints. Conventional 4D Gaussian representations model spatiotemporal appearance efficiently, but the restricted temporal evolution of each primitive makes complex nonlinear dynamics difficult to represent compactly. We propose a motion-expressive 4D Gaussian representation with time-varying means and covariances. By analytically differentiating Gaussian trajectories, we obtain Gaussian velocities and introduce Flow Splatting to render optical flow while accounting for camera motion, enabling dense motion supervision. This formulation jointly models scene appearance and motion within a unified set of 4D Gaussian primitives. We further introduce an initialization strategy based on the sampling theorem and a velocity consistency regularizer to stabilize optimization. Experiments on DAVIS and NVIDIA Dynamic Scenes demonstrate a favorable trade-off between reconstruction quality and efficiency under challenging monocular settings.
