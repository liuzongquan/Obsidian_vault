---
title: "QuantDemoire: Quantization with Outlier Aware for Image Demoir\\'eing"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2510.04066"
tags: ["QuantDemoire", "量化", "去摩尔纹"]
---

# QuantDemoire: Quantization with Outlier Aware for Image Demoir\'eing

提出面向去摩尔纹模型的训练后量化框架QuantDemoire，W4A4下比现有量化方法高4dB并在4090上加速2.3倍。

[阅读原文](https://arxiv.org/abs/2510.04066)

## 内容

arXiv:2510.04066v3 Announce Type: replace
Abstract: Demoir\'eing aims to remove moir\'e artifacts that often occur in images. While recent deep learning-based methods have achieved promising results, they typically require substantial computational resources, limiting their deployment on edge devices. Model quantization offers a compelling solution. However, directly applying existing quantization methods to demoir\'eing models introduces severe performance degradation. The main reasons are distribution outliers and weakened representations in smooth regions. To address these issues, we propose QuantDemoire, a post-training quantization framework tailored to demoir\'eing. It contains two key components. First, we introduce an outlier-aware quantizer to reduce errors from outliers. It uses sampling-based range estimation to reduce activation outliers and keeps a few extreme weights in FP16 with negligible cost. Second, we design a frequency-aware calibration strategy. It emphasizes low- and mid-frequency components during fine-tuning, which mitigates banding artifacts caused by low-bit quantization. Experiments validate that our QuantDemoire achieves large reductions in parameters and computation while maintaining quality. Meanwhile, it outperforms existing quantization methods by over 4 dB on W4A4. We implement a CUDA kernel for the mixed-precision branch and achieve a 2.3$\times$ end-to-end speedup on an RTX 4090 GPU. Code is released at: https://github.com/zhengchen1999/QuantDemoire.
