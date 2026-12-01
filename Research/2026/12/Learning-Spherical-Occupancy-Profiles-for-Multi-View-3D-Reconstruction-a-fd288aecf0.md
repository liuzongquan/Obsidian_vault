---
title: "Learning Spherical Occupancy Profiles for Multi-View 3D Reconstruction and Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.23206"
tags: ["SOP", "球面占据", "3D重建"]
---

# Learning Spherical Occupancy Profiles for Multi-View 3D Reconstruction and Generation

提出球面占据剖面SOP表示，结合光线条件解码器和生成式VAE，用于多视图3D重建与生成。

[阅读原文](https://arxiv.org/abs/2608.23206)

## 内容

arXiv:2608.23206v4 Announce Type: replace
Abstract: Spherical occupancy profiles (SOPs) encode radial stopping weights distilled from Gaussian fields fitted to multi-view images. We use this representation in a ray-conditioned decoder and a generative profile VAE with latent diffusion. On a fixed split of 999 Google Scanned Objects, a matched comparison finds lower teacher-profile Wasserstein error for a 96-bin SOP than for single-depth and three-layer heads. The paired depth interval for SOP versus three layers includes zero. The ray-conditioned decoder reaches a median normalized teacher-relative depth error of $0.0351$ on 90 test objects, versus $0.0384$ for its global-condition baseline. The global baseline has lower Chamfer against independent test scans. The generation experiments measure candidate spread, limited held-out scan coverage, and outcomes of image-only selection. The learned predictors use synthetic turntable views. A separate two-scene DTU study measures the fixed geometric front end on real photos.
