---
title: "PanWSR: Frequency Conditioned Wavelet Scale Recurrent Fusion for Pansharpening"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 64
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00786"
tags: ["PanWSR", "全色锐化", "小波融合"]
---

# PanWSR: Frequency Conditioned Wavelet Scale Recurrent Fusion for Pansharpening

PanWSR以频率条件化的尺度循环融合小波特征，在WorldView-3等数据上兼顾空间细节与光谱保真。

[阅读原文](https://arxiv.org/abs/2612.00786)

## 内容

arXiv:2612.00786v1 Announce Type: new
Abstract: Pansharpening aims to reconstruct images with high spatial and spectral fidelity by combining panchromatic and low-resolution multispectral observations. Wavelet decomposition provides a natural basis for separating structural information from directional details. However, multiscale fusion with independent blocks lacks explicit control over how coarse structural context is retained and refined at finer scales. We propose PanWSR, a Wavelet Scale-Recurrent Fusion Network that addresses this limitation through frequency-conditioned state updates. PanWSR carries a hidden state from coarse to fine scales and uses a shared update rule to progressively refine the fusion context. At its core is a Frequency-Conditioned Shared Recurrent Cell (FCSRC), where low-frequency panchromatic features and multispectral fusion features form the state observation, while directional high-frequency features modulate the recurrent gates. This design allows fine-scale directional information to control the retention of existing structure and the incorporation of new information. The updated state guides low-frequency correction to preserve the spectral reference, followed by direction-aware high-frequency injection to regulate spatial detail reconstruction. Together, these components coordinate structural refinement and detail reconstruction while preserving spectral information. Experiments on WorldView-3, QuickBird, and GaoFen-2 demonstrate competitive performance in spatial detail reconstruction and spectral preservation, with the best or tied-best results in 10 of 12 dataset-metric combinations under reduced-resolution evaluation.
