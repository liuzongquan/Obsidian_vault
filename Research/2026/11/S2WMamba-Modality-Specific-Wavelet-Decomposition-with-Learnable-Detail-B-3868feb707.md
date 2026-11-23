---
title: "S2WMamba: Modality-Specific Wavelet Decomposition with Learnable Detail Bands for Pansharpening"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2512.06330"
tags: ["S2WMamba", "全色锐化", "小波分解"]
---

# S2WMamba: Modality-Specific Wavelet Decomposition with Learnable Detail Bands for Pansharpening

提出S2WMamba，对空间与光谱轴分别做二维和一维小波分解且仅学习细节滤波，PanCollection上三个传感器降分辨率PSNR最优。

[阅读原文](https://arxiv.org/abs/2512.06330)

## 内容

arXiv:2512.06330v4 Announce Type: replace
Abstract: Pansharpening reconstructs a high-resolution multispectral image from a high-resolution panchromatic (PAN) image and a low-resolution multispectral (MS) image. The MS bands carry the colour that must be preserved, but they enter most networks as an undifferentiated feature dimension, mixed with the spatial correction before any spectral decomposition is formed. We propose S2WMamba (spatial, spectral, wavelet, Mamba), which treats the spatial and the spectral axes with different transforms: a two-dimensional wavelet decomposition applied to a learned embedding of the PAN image isolates spatial edges and textures, while a one-dimensional wavelet decomposition applied along the spectral axis of the fused cue separates the spectral base shared by all bands from the band-specific variation. In both transforms the approximation (low-pass) filter is fixed and carries no learned parameters, and only the detail filters are learned. The two branches are coupled in one direction: the spatial branch first reconstructs a correction to the upsampled MS image, which then conditions the input of the spectral branch. A Mamba-based aggregator merges the two branch outputs. On the PanCollection benchmark, S2WMamba attains the best reduced-resolution PSNR on each of WorldView-3 (39.502 dB), GF2 (50.083 dB) and QuickBird (38.802 dB), and in full resolution its HQNR is within 0.011 of the best on every sensor. Ablations show that the benefit of the cascade lies entirely in its direction: reversing it yields the same accuracy as removing the coupling altogether. Code: github.com/KagUYa66/S2WMamba; benchmark: github.com/liangjiandeng/PanCollection.
