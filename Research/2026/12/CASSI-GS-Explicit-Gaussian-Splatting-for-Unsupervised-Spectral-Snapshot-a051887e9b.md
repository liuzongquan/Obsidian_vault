---
title: "CASSI-GS: Explicit Gaussian Splatting for Unsupervised Spectral Snapshot Compressive Imaging"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40615"
tags: ["CASSI-GS", "高光谱重建", "高斯泼溅"]
---

# CASSI-GS: Explicit Gaussian Splatting for Unsupervised Spectral Snapshot Compressive Imaging

提出CASSI-GS，用显式高斯泼溅与低通正则重建CASSI光谱立方，减少条纹伪影。

[阅读原文](https://arxiv.org/abs/2611.40615)

## 内容

arXiv:2611.40615v1 Announce Type: new
Abstract: Coded aperture snapshot spectral imaging (CASSI) captures a 3D spatial-spectral cube in a single compressed 2D measurement, from which the cube must be reconstructed. Many unsupervised methods rely on deep networks, whose implicit priors are difficult to interpret. We investigate how Gaussian splatting (GS), an explicit representation with interpretable parameters, works when applied to the severely underdetermined inverse problem of CASSI, in which the measurement alone cannot determine the placement of the primitives. We find that (i) the standard density control of GS (splitting and spawning) does not work, so we control the density by merging only, and (ii) regularization is essential, especially against blotchy artifacts, which we suppress with a Hessian eigenvalue-ratio regularizer. We also share 2D spatial Gaussians across all bands, assign each primitive a continuous spectrum, and suppress ripples in the sum of the Gaussians with a low-pass filter whose width is set by the primitive spacing. The resulting method, CASSI-GS, outperforms the compared unsupervised methods on simulated data (KAIST and CAVE) and yields fewer streak and mesh-like artifacts on real data. Moreover, unlike pixel- or network-based reconstruction, the statistics of the primitives can reveal how a regularizer works beyond quantitative scores.
