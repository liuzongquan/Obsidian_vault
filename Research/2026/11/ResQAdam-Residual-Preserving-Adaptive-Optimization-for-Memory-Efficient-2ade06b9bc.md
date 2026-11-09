---
title: "ResQAdam: Residual-Preserving Adaptive Optimization for Memory-Efficient Quantization Aware Training"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.08924"
tags: ["ResQAdam", "量化感知训练", "优化器内存"]
---

# ResQAdam: Residual-Preserving Adaptive Optimization for Memory-Efficient Quantization Aware Training

ResQAdam保留单一BF16动量并对残差做符号更新，2比特量化感知训练下优化器状态内存降71%-74%。

[阅读原文](https://arxiv.org/abs/2611.08924)

## 内容

arXiv:2611.08924v1 Announce Type: cross
Abstract: Quantization-aware training (QAT) is the most reliable way to obtain accurate low-bit large language models (LLMs), but training with AdamW keeps two dense FP32 states for every weight matrix. We find that low-rank memory-efficient optimizers such as GaLore and LDAdam degrade substantially in QAT. A considerable part of the QAT momentum lies outside its top-r singular subspace, and projection-based methods discard this part at every step. We further observe that this residual remains useful when only its sign is kept. Based on these observations, we propose ResQAdam. It keeps a single BF16 momentum, applies Adam only to the r x r coordinates of the principal subspace, and adds a normalized sign update computed from the residual. We evaluate ResQAdam with two from-scratch QAT methods and three QAT fine-tuning pipelines, with weights quantized down to 2 bits. It reduces optimizer-state memory by 71% to 74% relative to AdamW, stays close to AdamW in most settings, and lowers training throughput by less than 2%.
