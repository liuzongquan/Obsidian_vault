---
title: "PCGS: Photometrically constrained Gaussian splatting for sparse-view asteroid shape reconstruction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39885"
tags: ["PCGS", "小行星重建", "高斯泼溅"]
---

# PCGS: Photometrically constrained Gaussian splatting for sparse-view asteroid shape reconstruction

提出PCGS用视角无关反照率和月面朗伯光照约束高斯泼溅，从约50张图像重建小行星亚米级全球形状，误差0.50至0.62米。

[阅读原文](https://arxiv.org/abs/2611.39885)

## 内容

arXiv:2611.39885v1 Announce Type: new
Abstract: Global asteroid shape models are needed within days of spacecraft arrival from only a few dozen images. Gaussian splatting reconstructs surfaces in tens of minutes, but its view-dependent colours can absorb topographic shading. We propose photometrically constrained Gaussian splatting (PCGS), in which planar surfels carry a view-independent scalar albedo shaded by a lunar-Lambert law under known solar illumination. A scaled night-side band excludes unlit terrain from the silhouette loss. A phase-dependent strategy applies albedo total-variation regularisation below 15 degrees and detached Sun-view cast shadows at higher phase angles, followed by reference-free depth-consensus meshing. We evaluate PCGS against six baselines on five spacecraft image datasets of Itokawa, Ryugu, and Bennu spanning phase angles of 7 to 60 degrees. PCGS achieves mean shape errors of 0.59 m on Itokawa, 0.62 m on Ryugu (19 degrees), and 0.50 m on Bennu, compared with 0.85, 1.13, and 0.53 m for COLMAP dense MVS, respectively. On Bennu, reverting to view-dependent colour or removing night-side protection increases the first-split mean error from 0.51 m to 4.7 m and 4.2 m, respectively. Enclosed volumes agree with mission references within 0.38% after registration and 3.4% at nominal trajectory scale. PCGS produces watertight sub-metre global shape models from roughly 50 early-rendezvous images with about 30 min of training on a single GPU.
