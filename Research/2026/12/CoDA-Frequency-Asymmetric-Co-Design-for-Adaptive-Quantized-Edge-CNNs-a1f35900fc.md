---
title: "CoDA: Frequency-Asymmetric Co-Design for Adaptive Quantized Edge CNNs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2505.20890"
tags: ["CoDA", "边缘CNN", "量化适应"]
---

# CoDA: Frequency-Asymmetric Co-Design for Adaptive Quantized Edge CNNs

CoDA联合量化感知训练与频率感知BN，在CIFAR10-C和ImageNet-C上提升边缘CNN适应精度。

[阅读原文](https://arxiv.org/abs/2505.20890)

## 内容

arXiv:2505.20890v2 Announce Type: replace-cross
Abstract: Edge vision models must be both compact and adaptive: they are compressed before deployment, yet operate in sensing environments that shift after deployment. Quantization-aware training enables efficient inference but usually produces a static source-domain model, while test-time adaptation improves robustness but often requires backpropagation, mutable full-precision weights, or extra memory. We present CoDA, a frequency-asymmetric co-design for quantized, batch-normalized edge convolutional neural networks (CNNs). During training, CoDA performs QAT on low-frequency reconstructions, encouraging low-bit models to learn domain-stable visual structure. During deployment, CoDA performs Frequency-Aware Batch Normalization, a forward-only adaptation method that updates only normalization statistics from unlabeled target inputs, using high-frequency target cues to capture current sensing conditions. CoDA requires no source data, labels, backpropagation, optimizer state, or weight updates. Across corruption and rendition shifts, bit-widths, QAT methods, and CNN backbones, CoDA improves accuracy by up to 8.63 pp on CIFAR10-C and 6.99 pp on ImageNet-C over forward-only TTA baselines. Beyond accuracy gains, CoDA improves the accuracy-efficiency tradeoff with INT8 execution of compute-heavy layers on edge platforms.
