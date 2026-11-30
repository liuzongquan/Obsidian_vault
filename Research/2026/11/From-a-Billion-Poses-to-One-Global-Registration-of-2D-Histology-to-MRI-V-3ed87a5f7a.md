---
title: "From a Billion Poses to One: Global Registration of 2D Histology to MRI Volumes"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36553"
tags: ["组织学配准", "MRI", "6-DoF定位"]
---

# From a Billion Poses to One: Global Registration of 2D Histology to MRI Volumes

提出无需初始化的跨模态方法，用FFT评估5.4亿候选位姿，将2D组织切片定位到3D MRI。

[阅读原文](https://arxiv.org/abs/2611.36553)

## 内容

arXiv:2611.36553v1 Announce Type: new
Abstract: Localizing 2D histological sections within 3D magnetic resonance images (MRI) could transform neuropathology and brain
banking by enabling spatial population analyses on a common 3D coordinate frame. This is a challenging problem due to
differences in image appearance, tissue deformation, and the vast 6-DoF search space. Existing methods typically operate
within a single modality or require pose initialization. We present an initialization-free, cross-modal method that
recovers the full 6-DoF pose of a histological section in an MRI of the same specimen. Our approach uses two lightweight
encoders to extract histology and MRI features, scoring candidate poses by comparing histological features with planar
samples of the MRI feature volume, encoded only once. Crucially, the score is linear in the encoded volume, enabling
efficient evaluation of 5.4 x 10^8 candidate poses per section using fast Fourier transforms. We train the encoders
contrastively with hard negatives mined by the same global search. When multiple parallel sections are available, we
aggregate their evidence to estimate a shared orientation ("block mode"). Experiments on synthetic sections demonstrate
robustness to arbitrary orientations and to random in-plane displacement fields of up to 3 mm RMS. On a real histological
dataset (NextBrain), 86.7% of sections stained with LFB and 78.8% with H&E are localized within 5 degrees and 2 mm of the
reference pose in block mode, outperforming a state-of-the-art, training-free approach (MIND-SSC) by 20 points on LFB. The
single-section mode achieves 71.7% and 63.1%, respectively. Our code and trained models will be made publicly available.
