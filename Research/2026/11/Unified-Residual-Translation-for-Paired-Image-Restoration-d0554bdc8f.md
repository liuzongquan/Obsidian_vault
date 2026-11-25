---
title: "Unified Residual Translation for Paired Image Restoration"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22655"
tags: ["URT", "图像复原", "残差翻译"]
---

# Unified Residual Translation for Paired Image Restoration

提出统一残差翻译器URT，分离固定维度映射与学习残差，用同一训练规则覆盖MRI、SAR-光学等六种设置。

[阅读原文](https://arxiv.org/abs/2611.22655)

## 内容

arXiv:2611.22655v2 Announce Type: replace
Abstract: Paired image restoration spans changes in imaging contrast, sensor modality, and spatial resolution. These settings differ in their input channels and target grids, raising the question of how much of the prediction pipeline must be specialized to each task. We present the Unified Residual Translator (URT), which separates fixed channel and scale mapping from learned residual prediction. A deterministic reference uses channel averaging, replication, or bicubic interpolation to match the target dimensions, while a NAFNet encoder-decoder predicts an additive correction from the complete input. Separately trained instances share the prediction rule, $\ell\_1$ objective, and optimizer across MRI contrast synthesis, visible-to-infrared translation, SAR-to-optical translation, and real-camera super-resolution. Across six task and scale settings, URT achieves the highest PSNR and SSIM among the evaluated baselines on IXI, SEN1-2, and RealSR $\times3$ and $\times4$. It reaches 30.774dB on IXI and 13.478dB on SEN1-2, with luminance PSNR of 33.596, 28.742, and 27.342dB at the three RealSR scales. On LLVIP, it ranks second in PSNR and SSIM. A study of four spectral alternatives identifies complementary benefits of fitted references and bandwise residual gains. Together, these results support explicit dimensional alignment and learned residual correction as a common formulation for heterogeneous paired imaging tasks.
