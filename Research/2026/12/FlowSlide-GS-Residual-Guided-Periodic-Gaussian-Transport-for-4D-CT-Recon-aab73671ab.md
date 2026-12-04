---
title: "FlowSlide-GS: Residual-Guided Periodic Gaussian Transport for 4D CT Reconstruction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35384"
tags: ["FlowSlide-GS", "4D CT重建", "高斯传输"]
---

# FlowSlide-GS: Residual-Guided Periodic Gaussian Transport for 4D CT Reconstruction

提出FlowSlide-GS用共享周期高斯传输估计呼吸运动并控制局部修正范围，13个公开与10个私有病例上体积PSNR较X²-Gaussian复现分别提升1.65与0.59dB。

[阅读原文](https://arxiv.org/abs/2611.35384)

## 内容

arXiv:2611.35384v1 Announce Type: cross
Abstract: Sparse-view four-dimensional computed tomography (4D CT) pools observations across respiratory phases to constrain motion under limited angular coverage. This coupling can propagate a local correction to other phases and degrade their reconstructions. We introduce FlowSlide-GS, which uses shared periodic Gaussian transport to estimate respiratory motion and controls where local corrections take effect. Projection-loss gradients select Gaussian primitives for directional correction. A masked periodic residual dictionary then refines selected phase centers with the shared model frozen, preserving the reconstructed volumes at inactive centers. A separate calibration step uses same-phase training residuals to refine normalized projections with the volumes held fixed. Across 13 public and 10 private cases evaluated with prepared or simulated projections, FlowSlide-GS improves mean volumetric PSNR by 1.65 and 0.59~dB, respectively, over our reproduction of $X^2$-Gaussian.
