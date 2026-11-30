---
title: "Benchmarking MoE Training on Ironwood, Part 1: Scaling to 8K Chips"
source: "Google Developers Blog"
category: "技术工程"
score: 84
published: ""
link: "https://developers.googleblog.com/benchmarking-moe-training-on-ironwood-part-1-scaling-to-8k-chips/"
tags: ["MoE训练", "Ironwood", "MaxText"]
---

# Benchmarking MoE Training on Ironwood, Part 1: Scaling to 8K Chips

谷歌详解用 MaxText 与 JAX 在8192颗 Ironwood 芯片上训练 MoE 模型的基准与扩展策略。

[阅读原文](https://developers.googleblog.com/benchmarking-moe-training-on-ironwood-part-1-scaling-to-8k-chips/)

## 内容

This blog post details how to benchmark and scale large Mixture-of-Experts (MoE) models like DeepSeek-V3 up to 8,192 Ironwood chips using MaxText and JAX. It highlights developer strategies such as combining heavy Fully Sharded Data Parallelism (FSDP) with Expert Parallelism (EP), integrating FP8 quantization to slash communication overhead, and applying custom kernel optimizations like GMM v2 and splash attention to maximize training efficiency.
