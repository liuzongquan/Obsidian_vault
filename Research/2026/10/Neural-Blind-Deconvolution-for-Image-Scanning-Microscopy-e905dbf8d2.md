---
title: "Neural Blind Deconvolution for Image Scanning Microscopy"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.40088"
tags: ["盲反卷积", "DIP", "图像扫描显微"]
---

# Neural Blind Deconvolution for Image Scanning Microscopy

提出免训练盲DIP框架，联合估计标本与探测器相关PSF用于图像扫描显微。

[阅读原文](https://arxiv.org/abs/2610.40088)

## 内容

arXiv:2610.40088v1 Announce Type: new
Abstract: Image scanning microscopy (ISM) acquires one scanned image per detector element, which are then fused into a single image by multi-image deconvolution to obtain a super-resolved image. Its accuracy, however, depends on point spread function (PSF) models that sample- and system-induced aberrations often invalidate. Since differences between the scanned images encode aberration information, we propose a training-free blind Deep Image Prior (DIP) framework that jointly estimates the specimen and the detector-dependent PSFs. The PSFs are parametrised through the detector geometry and shared excitation and emission PSFs, reducing the unknowns while preserving the physical ISM model, and a Gaussian pre-initialisation stabilises the blind optimisation. On experimental tubulin data, blind DIP recovers finer filamentous structures than multi-image deconvolution and DIP with fixed theoretical PSFs, while adapting the PSFs to the measurements.
