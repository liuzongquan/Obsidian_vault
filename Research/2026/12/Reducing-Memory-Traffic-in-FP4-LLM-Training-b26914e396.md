---
title: "Reducing Memory Traffic in FP4 LLM Training"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39032"
tags: ["FP4训练", "内存流量", "Blackwell"]
---

# Reducing Memory Traffic in FP4 LLM Training

分析Blackwell上FP4训练的两类全局内存流量边界，提出生产者本地量化与寄存器FP32累加，内核时间降9.28%。

[阅读原文](https://arxiv.org/abs/2611.39032)

## 内容

arXiv:2611.39032v1 Announce Type: cross
Abstract: Native FP4 training retains higher-precision gradient computation and weight-gradient accumulation. Our characterization of NVIDIA Transformer Engine on Blackwell identifies two sources of intermediate global-memory traffic: a numerical boundary, where unavailable scaling information forces gradient materialization, and a kernel boundary, where separate microbatch GEMMs repeatedly store and reload FP32 accumulators. Together, these create a global-memory boundary not inherently required by FP4 arithmetic. We address the numerical boundary through \emph{producer-local FP4 quantization}, converting gradients within their producing kernels to avoid intermediate BF16 transfers. We address the kernel boundary through register-resident FP32 accumulation across microbatch GEMMs, preserving accumulation order. Under a fixed operand-memory budget, two-microbatch windows across all projections recover 69% of the training-step time savings of four-microbatch accumulation across all projections with roughly one-third of the additional operand storage. On Blackwell, our implementation reduces GPU kernel time by 9.28\% and improves CUDA Graph training throughput by 9.63%, with a sustained 9.7% improvement over 20 million training tokens and comparable validation perplexity to Transformer Engine NVFP4. FP32 accumulation matches the sequential reference bit for bit across more than 1.2 billion elements. On AMD MI210, optimized software-emulated MXFP4 execution using BF16 GEMMs improves training throughput by 30.9% over the corresponding MXFP4 reference.
