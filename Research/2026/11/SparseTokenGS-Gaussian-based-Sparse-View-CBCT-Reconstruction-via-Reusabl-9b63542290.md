---
title: "SparseTokenGS: Gaussian-based Sparse-View CBCT Reconstruction via Reusable Token Pool"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.38360"
tags: ["SparseTokenGS", "稀疏视角CBCT", "高斯重建"]
---

# SparseTokenGS: Gaussian-based Sparse-View CBCT Reconstruction via Reusable Token Pool

提出可复用token池的高斯稀疏视角CBCT重建，六视角牙科扫描PSNR达29.51dB。

[阅读原文](https://arxiv.org/abs/2610.38360)

## 内容

arXiv:2610.38360v2 Announce Type: replace-cross
Abstract: Sparse-view cone-beam computed tomography is widely used for fast, low-dose volumetric imaging and lesion localization in dentistry and image-guided interventions, but it introduces severe artifacts. Feed-forward Gaussian methods transfer the reconstruction cost to training and decode each coordinate from projection-aligned features and neighboring anchors. However, information from the whole scan is written only when the field is constructed and cannot be retrieved during coordinate decoding, leaving the volume inconsistent within the scan. This is a common limitation of such methods: once the field is fixed, decoding uses only local features and reconstruction quality drops substantially. We propose SparseTokenGS, a Gaussian-based method for sparse-view cone-beam computed tomography reconstruction via a reusable token pool. Anchor Token Fusion and Point-Token Attention query this shared pool at the anchors and at the query coordinates, respectively. The local Gaussian prior is retained, and the volume is reconstructed in one forward pass, without per-scan optimization or a projection-domain loss. On three public chest and dental datasets, SparseTokenGS achieves the highest reconstruction performance among the compared methods. On clinical dental scans, reconstruction from only six projections reaches 29.51 decibels in peak signal-to-noise ratio and a structural similarity of 0.842 against the full-view reference, and off-the-shelf tooth-and-pulp segmentation keeps these structures separable for root-canal localization. Experiments on volcanic rock and chicken show performance after same-object adaptation. A reusable token pool gives feed-forward reconstruction a mechanism that keeps scan-wide context available through decoding and can benefit future rapid clinical lesion localization and analysis. The code is available at: https://github.com/FrankDengAI/SparseTokenGS.
