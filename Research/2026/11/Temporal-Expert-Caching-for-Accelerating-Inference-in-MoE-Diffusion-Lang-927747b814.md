---
title: "Temporal Expert Caching for Accelerating Inference in MoE Diffusion Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36634"
tags: ["MoE缓存", "扩散语言模型", "推理加速"]
---

# Temporal Expert Caching for Accelerating Inference in MoE Diffusion Language Models

利用去噪步间隐状态与专家路由的时间局部性，提出专家输出缓存与权重预取，12GB显存下较HF Accelerate中位快9倍。

[阅读原文](https://arxiv.org/abs/2611.36634)

## 内容

arXiv:2611.36634v1 Announce Type: cross
Abstract: Diffusion models have become the industry standard for image and video generation, with properties such as parallel decoding and bidirectional context distinguishing them from classical autoregressive alternatives. Diffusion language models (DLMs) bring the same principles to text, and recent models are competitive with autoregressive ones on code and mathematical reasoning. Sparse mixture-of-experts (MoE) variants such as the LLaDA series make these models more practical, offering large-model quality at a fraction of the per-token compute. On memory-constrained GPUs such as 12 GB consumer cards, however, the ~32 GB of expert weights do not fit, and each of the dozens of denoising steps reloads them from host memory. Weight transfer, not compute, then dominates generation time. We identify two properties of iterative denoising that make most of this cost avoidable: between consecutive steps, per-token hidden states barely change (cosine similarity 0.97), and each layer routes to nearly the same set of experts (Jaccard overlap 0.94-0.97). We exploit this temporal locality with three mechanisms: per-expert output caching that skips unchanged tokens, temporal weight prefetching driven by previous-step routing, and a CPU SwiGLU fallback for misses. Across two LLaDA-mini models, two GPU architectures (L40S and A6000), and seven benchmarks, the combined system is a median 9x faster end-to-end than HF Accelerate at a 12 GB budget, with task accuracy preserved within run-to-run variance.
