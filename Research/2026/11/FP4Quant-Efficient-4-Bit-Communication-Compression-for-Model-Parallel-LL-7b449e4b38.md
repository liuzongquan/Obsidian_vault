---
title: "FP4Quant: Efficient 4-Bit Communication Compression for Model-Parallel LLM Training"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04323"
tags: ["FP4Quant", "通信压缩", "模型并行"]
---

# FP4Quant: Efficient 4-Bit Communication Compression for Model-Parallel LLM Training

提出FP4Quant微分组FP4压缩框架，在H100/Qwen-7B上端到端吞吐较BF16提升最高1.56倍。

[阅读原文](https://arxiv.org/abs/2611.04323)

## 内容

arXiv:2611.04323v1 Announce Type: new
Abstract: The rapid scaling of large language models (LLMs) has made communication overhead a critical bottleneck in distributed model-parallel training. Although existing low-precision compression methods can effectively reduce communication costs, further reducing the communication footprint to ultra-low-bit formats such as FP4 introduces new challenges, including limited numerical range, sub-byte storage overhead, and increased computational cost from fine-grained quantization. In this paper, we present \textbf{FP4Quant}, a micro-grouped FP4 compression framework for efficient model-parallel LLM training. FP4Quant integrates a micro-grouped dual-scale FP4 quantization mechanism to preserve local tensor distribution characteristics, a warp-cooperative FP4 packing scheme to enable efficient sub-byte data representation, and a hybrid two-level FWHT pipeline to mitigate quantization errors with GPU-aware execution optimization. Experiments on NVIDIA H100 GPUs with Qwen-7B demonstrate up to 1.56$\times$ end-to-end throughput improvement over BF16, revealing a trade-off between throughput and model quality.
