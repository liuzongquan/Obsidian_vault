---
title: "PrismServe: Efficient LLM Serving on Heterogeneous Accelerator Clusters"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2508.09204"
tags: ["PrismServe", "异构集群", "LLM推理"]
---

# PrismServe: Efficient LLM Serving on Heterogeneous Accelerator Clusters

提出异构加速器集群上的LLM服务系统PrismServe，吞吐为流水线部署的2.0-2.6倍，P99每token时延降55-65%。

[阅读原文](https://arxiv.org/abs/2508.09204)

## 内容

arXiv:2508.09204v3 Announce Type: replace-cross
Abstract: Serving large language models across heterogeneous accelerators is challenging because partitioning a replica across device types introduces communication overhead during autoregressive decoding, while deploying complete quantized replicas can degrade model quality. We present PrismServe, a serving system that combines request-level collaboration across heterogeneous hardware with a mixture of quantized experts derived from the same foundation model. Each expert executes within a group of same-type accelerators in a single node, while a two-level router selects an expert based on predicted response quality and then selects a replica according to load and prefix-cache locality. Implemented on unmodified vLLM, PrismServe achieves 2.0--2.6$\times$ the throughput of cross-node or cross-vendor full-precision pipelined deployments and reduces P99 time per output token by 55--65\% when serving Qwen3-14B on 48 accelerators from three vendors. Across Qwen3-8B, Qwen3-14B, and Qwen3-32B on five downstream tasks, PrismServe outperforms the best single quantization method by 2.0--4.3 points while remaining within 1.4 points of full-precision accuracy. Our code is available at https://anonymous.4open.science/r/LLM-Inference-System-B000/
