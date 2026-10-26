---
title: "NUViT: Vision Transformers for Fourier Space Data"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32041"
tags: ["NUViT", "傅里叶空间", "非均匀分词"]
---

# NUViT: Vision Transformers for Fourier Space Data

NUViT重设计分词、表示与位置编码以适配傅里叶空间数据，在MRI标注与冷冻电镜分析上优于标准ViT。

[阅读原文](https://arxiv.org/abs/2610.32041)

## 内容

arXiv:2610.32041v1 Announce Type: new
Abstract: Vision Transformers (ViTs) have demonstrated strong performance in many computer vision tasks but do not naturally extend beyond the natural image domain. One important example is Fourier-space data, which is used to represent a rich and diverse set of modalities, including medical imaging and microscopy. Standard ViT tokenization partitions an image into square patches on a Cartesian grid, which poorly fit the frequency and phase structure of Fourier-space data. We introduce Non-Uniform ViT, a simple, general-purpose vision transformer that redesigns image tokenization, data representation, and positional encoding to respect this structure. Experiments on Fourier-domain image classification, 2D crystal lattice identification, MRI annotation, and cryo-EM protein heterogeneity analysis show that NUViT consistently captures the structure of Fourier data better than standard architectures.
