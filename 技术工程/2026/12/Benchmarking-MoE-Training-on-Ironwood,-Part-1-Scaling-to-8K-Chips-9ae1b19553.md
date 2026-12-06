---
title: "Benchmarking MoE Training on Ironwood, Part 1: Scaling to 8K Chips"
source: "Google Developers Blog"
category: "技术工程"
score: 80
published: ""
link: "https://developers.googleblog.com/benchmarking-moe-training-on-ironwood-part-1-scaling-to-8k-chips/"
tags: ["DeepSeek-V3", "MaxText", "FSDP+EP"]
---

# Benchmarking MoE Training on Ironwood, Part 1: Scaling to 8K Chips

介绍用 MaxText 与 JAX 将 DeepSeek-V3 等 MoE 模型扩展至 8192 颗 Ironwood 芯片的训练策略，含 FP8 量化与自定义 kernel 优化。

[阅读原文](https://developers.googleblog.com/benchmarking-moe-training-on-ironwood-part-1-scaling-to-8k-chips/)

## 内容

This blog post details how to benchmark and scale large Mixture-of-Experts (MoE) models like DeepSeek-V3 up to 8,192 Ironwood chips using MaxText and JAX. It highlights developer strategies such as combining heavy Fully Sharded Data Parallelism (FSDP) with Expert Parallelism (EP), integrating FP8 quantization to slash communication overhead, and applying custom kernel optimizations like GMM v2 and splash attention to maximize training efficiency.
