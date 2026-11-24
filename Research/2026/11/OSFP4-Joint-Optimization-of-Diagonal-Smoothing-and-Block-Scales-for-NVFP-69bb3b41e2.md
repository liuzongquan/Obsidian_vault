---
title: "OSFP4: Joint Optimization of Diagonal Smoothing and Block Scales for NVFP4 Quantization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.08231"
tags: ["OSFP4", "NVFP4量化", "对角平滑"]
---

# OSFP4: Joint Optimization of Diagonal Smoothing and Block Scales for NVFP4 Quantization

提出NVFP4量化方案OSFP4，联合优化对角平滑矩阵与块缩放，评测中平均精度最高并保留约94-97%预填充吞吐。

[阅读原文](https://arxiv.org/abs/2610.08231)

## 内容

arXiv:2610.08231v2 Announce Type: replace
Abstract: NVFP4 is an attractive datatype for large language model (LLM) inference, offering compact storage and native tensor-core acceleration. However, preserving accuracy using NVFP4 requires careful quantization. In this work we develop a novel quantization scheme called Optimized Smoothing and Scaling for NVFP4 (OSFP4). For each linear projection it uses a diagonal smoothing matrix whose entries are optimized to minimize the squared matrix-product quantization error under NVFP4, taking into account the rounding procedure that is used (either round-to-nearest, or GPTQ-style successive interference cancellation). This requires performing joint optimization on the smoothing entries as well as the block scales, which is facilitated by analyzing a multiplicative-dither FP4 quantizer instead of the fixed deterministic one. Experiments show that OSFP4 achieves the highest average accuracy among the evaluated competitors in the corresponding quantization settings, while retaining approximately 94-97\% of vendor NVFP4 prefill throughput on the measured workloads. Our code is available in https://github.com/neriahbd/OSFP4
