---
title: "JND-Guided Light-Weight Neural Pre-Filter for Perceptual Image Coding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2510.10648"
tags: ["JND预滤波", "图像编码", "轻量CNN"]
---

# JND-Guided Light-Weight Neural Pre-Filter for Perceptual Image Coding

开源频域JND预滤波基准FJNDF-Pytorch，并提出仅7.15 GFLOPs的轻量CNN提升感知编码效率。

[阅读原文](https://arxiv.org/abs/2510.10648)

## 内容

arXiv:2510.10648v3 Announce Type: replace-cross
Abstract: Just Noticeable Distortion (JND)-guided pre-filter is a promising technique for improving the perceptual compression efficiency of image coding. However, existing methods are often computationally expensive, and the field lacks standardized benchmarks for fair comparison. To address these challenges, this paper introduces a twofold contribution. First, we develop and open-source FJNDF-Pytorch, a unified benchmark for frequency-domain JND-Guided pre-filters. Second, leveraging this platform, we propose a complete learning framework for a novel, lightweight Convolutional Neural Network (CNN). Experimental results demonstrate that our proposed method achieves state-of-the-art compression efficiency, consistently outperforming competitors across multiple datasets and encoders. In terms of computational cost, our model is exceptionally lightweight, requiring only 7.15 GFLOPs to process a 1080p image, which is merely 14.1% of the cost of recent lightweight network. Our work presents a robust, state-of-the-art solution that excels in both performance and efficiency, supported by a reproducible research platform. The open-source implementation is available at https://github.com/viplab-fudan/FJNDF-Pytorch.
