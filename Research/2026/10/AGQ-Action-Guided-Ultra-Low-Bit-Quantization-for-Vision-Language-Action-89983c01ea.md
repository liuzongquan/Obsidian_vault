---
title: "AGQ: Action-Guided Ultra-Low-Bit Quantization for Vision-Language-Action Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.33074"
tags: ["AGQ", "VLA量化", "W3 92.7%"]
---

# AGQ: Action-Guided Ultra-Low-Bit Quantization for Vision-Language-Action Models

提出动作引导的超低比特量化AGQ，按动作敏感度与权重恢复代价分配矩阵位宽，LIBERO上W3达92.7%成功率、W1.5配置实现6.10倍压缩。

[阅读原文](https://arxiv.org/abs/2610.33074)

## 内容

arXiv:2610.33074v1 Announce Type: new
Abstract: Vision-language-action (VLA) models enable robots to perform tasks specified through natural-language instructions, but their large weight footprint challenges deployment on memory-constrained onboard platforms. Ultra-low-bit quantization reduces this footprint, yet preserving task performance and controlling weight recovery costs remain challenging. We propose Action-Guided Quantization, which combines action sensitivity with a measured proxy for weight recovery cost to allocate matrix bitwidths under storage budgets. Per-channel calibration compensates for quantization error, while a uniform bitwidth within each matrix preserves regular layouts. Bit-dependent grouped lossless coding reduces resident weight storage, and block-wise recovery limits temporary buffers. On LIBERO, AGQ achieves 92.7% task success at W3, exceeding AWQ and GPTQ by 1.2 and 3.7 percentage points, respectively, and retains 70.5% success at W2.5. An asymmetric configuration, denoted W1.5$^{\*}$, uses W4 vision weights and a parameter-weighted average of 1.5 bits for language weights. With lossless coding, it achieves $6.10\times$ complete-model compression relative to BF16 while retaining 25.5% task success. Code and experimental results are available at https://github.com/Qiuxu00/AGQ
