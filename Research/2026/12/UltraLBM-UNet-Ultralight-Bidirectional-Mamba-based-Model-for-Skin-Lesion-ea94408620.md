---
title: "UltraLBM-UNet: Ultralight Bidirectional Mamba-based Model for Skin Lesion Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2512.21584"
tags: ["UltraLBM-UNet", "皮肤分割", "Mamba"]
---

# UltraLBM-UNet: Ultralight Bidirectional Mamba-based Model for Skin Lesion Segmentation

提出双向Mamba轻量U-Net变体做皮肤病灶分割，仅0.034M参数，手机端54.9FPS。

[阅读原文](https://arxiv.org/abs/2512.21584)

## 内容

arXiv:2512.21584v2 Announce Type: replace
Abstract: Skin lesion segmentation is a crucial step in dermatology for guiding clinical decision-making. However, existing methods for accurate, robust, and resource-efficient lesion analysis have limitations, including low performance and high computational complexity. To address these limitations, we propose UltraLBM-UNet, a lightweight U-Net variant that integrates a bidirectional Mamba-based global modeling mechanism with multi-branch local feature perception. The proposed architecture integrates efficient local feature injection with bidirectional state-space modeling, enabling richer contextual interaction across spatial dimensions while maintaining computational compactness suitable for point-of-care deployment. Extensive experiments on the ISIC 2017, ISIC 2018, and PH2 datasets demonstrate that our model consistently achieves state-of-the-art segmentation accuracy, outperforming existing lightweight and Mamba counterparts with only 0.034M parameters and 0.060 GFLOPs. In addition, we introduce a hybrid knowledge distillation strategy to train an ultra-compact student model, where the distilled variant UltraLBM-UNet-T, with only 0.011M parameters and 0.019 GFLOPs, achieves competitive segmentation performance. These results highlight the suitability of UltraLBM-UNet for point-of-care deployment, where accurate and robust lesion analyses are essential. Furthermore, on-device inference experiments on a consumer smartphone demonstrate that UltraLBM-UNet-T achieves 18.2 ms latency (54.9 FPS) and UltraLBM-UNet achieves 20.8 ms (48.1 FPS) at $256 \times 256$ resolution with batch size 1 via ONNX Runtime, ranking first and second respectively among all evaluated methods in mobile deployment speed. The source code is publicly available at https://github.com/LinLinLin-X/UltraLBM-UNet.
