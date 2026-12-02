---
title: "PGGR-Splat: Differentiable Polarization Guidance for Feed-Forward Gaussian Geometry Refinement"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01184"
tags: ["PGGR-Splat", "偏振", "高斯泼溅"]
---

# PGGR-Splat: Differentiable Polarization Guidance for Feed-Forward Gaussian Geometry Refinement

提出PGGR-Splat，用可微偏振引导对前馈高斯泼溅做测试时几何细化，在不更新RGB骨干权重下提升反射与无纹理表面重建精度。

[阅读原文](https://arxiv.org/abs/2612.01184)

## 内容

arXiv:2612.01184v1 Announce Type: new
Abstract: Feed-forward Gaussian Splatting enables efficient 3D reconstruction from sparse RGB views, yet plausible renderings may conceal geometric inaccuracies, particularly on reflective and textureless surfaces. Polarization provides complementary geometric cues, but existing polarization-guided methods rely on costly per-scene optimization, while large-scale polarimetric training data remain scarce. To address these limitations, we propose PGGR-Splat, a polarization-guided test-time geometry refinement framework that preserves pretrained RGB backbones without updating their weights. Exploiting the differentiable Gaussian-normal-polarization mapping, our two-stage strategy first optimizes RGB input perturbations by backpropagating polarization gradients through the frozen backbone, then directly refines Gaussian centers and orientations using a shared 3D displacement field and bounded rotation updates. Experiments on three datasets covering synthetic and real-world scenes demonstrate more accurate surface reconstruction than representative RGB feed-forward methods, with substantially shorter reconstruction times than conventional per-scene polarization-guided approaches.
