---
title: "Adaptive Local Frequency Filtering for Fourier-Encoded Implicit Neural Representations"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.02846"
tags: ["AFINR", "傅里叶编码", "隐式表示"]
---

# Adaptive Local Frequency Filtering for Fourier-Encoded Implicit Neural Representations

提出AFINR空间自适应频率调制，CAFE+在Kodak提升3.95dB。

[阅读原文](https://arxiv.org/abs/2604.02846)

## 内容

arXiv:2604.02846v3 Announce Type: replace
Abstract: Implicit neural representations (INRs) commonly employ Fourier features to alleviate spectral bias and represent high-frequency signals. Fourier encodings, however, use the same frequency representation across spatial locations despite the spatially varying frequency content of natural signals. We propose Adaptive Frequency Implicit Neural Representation (AFINR), a spatially adaptive frequency-conditioning framework for Fourier encoded INRs. A sampling compatible Fourier dictionary first defines the explicit frequency support, and a learnable spatial control field then modulates the admitted Fourier components before decoding. The control field is parameterized in the discrete cosine transform (DCT) domain to provide a compact and continuously queryable spatial representation. AFINR can be combined with different coordinate decoders, including ReLU, SIREN, CAFE, and CAFE+. Experiments on Kodak and DIV2K show consistent average improvements across these decoder families. In particular, AFINR-CAFE+ improves CAFE+ by 3.95 dB on Kodak and 3.50 dB on DIV2K. Ablation studies characterize the effects of adaptive-field parameterization, DCT coefficient retention, and frequency-response parameters, while learned spatial responses show position-dependent use of the admitted Fourier components.
