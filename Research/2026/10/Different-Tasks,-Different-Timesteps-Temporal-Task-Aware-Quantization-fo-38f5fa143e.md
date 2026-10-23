---
title: "Different Tasks, Different Timesteps: Temporal Task-Aware Quantization for Diffusion Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31198"
tags: ["T2Quant", "扩散语言模型", "混合精度量化"]
---

# Different Tasks, Different Timesteps: Temporal Task-Aware Quantization for Diffusion Language Models

揭示扩散语言模型量化敏感度随任务与去噪步变化，T2Quant按无标签信号分配精度，最高提升6.7分。

[阅读原文](https://arxiv.org/abs/2610.31198)

## 内容

arXiv:2610.31198v1 Announce Type: new
Abstract: Diffusion Language Models (DLMs) introduce unique quantization challenges due to their iterative denoising process. In this work, we reveal that quantization sensitivity is both taskand time-dependent, with different downstream tasks exhibiting distinct precision requirements across denoising steps. We further show that these patterns can be predicted without groundtruth labels or task-specific evaluation metrics. Building on these findings, we introduce T 2Quant, a task and time-aware mixedprecision quantization framework that uses a label-free sensitivity signal to optimally allocate activation precision across denoising steps under a fixed bit-width budget. Extensive experiments across three DLMs and six benchmarks demonstrate that T 2Quant consistently improves the average accuracy of existing quantization methods, achieving gains of up to 6.7 percentage points under the same budget.
