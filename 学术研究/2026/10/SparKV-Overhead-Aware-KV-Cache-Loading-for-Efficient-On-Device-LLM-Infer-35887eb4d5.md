---
title: "SparKV: Overhead-Aware KV Cache Loading for Efficient On-Device LLM Inference"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 82
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2604.21231"
tags: ["SparKV", "端侧LLM", "KV缓存"]
---

# SparKV: Overhead-Aware KV Cache Loading for Efficient On-Device LLM Inference

提出SparKV自适应KV加载框架，结合云端流式与端侧计算，首token时间降低1.3-5.1倍。

[阅读原文](https://arxiv.org/abs/2604.21231)

## 内容

arXiv:2604.21231v3 Announce Type: replace-cross
Abstract: Efficient inference for on-device Large Language Models (LLMs) remains challenging due to limited hardware resources and the high cost of the prefill stage, which processes the full input context to construct Key-Value (KV) caches. We present SparKV, an adaptive KV loading framework that combines cloud-based KV streaming with on-device computation. SparKV models the cost of individual KV chunks and decides whether each chunk should be streamed or computed locally, while overlapping the two execution paths to reduce latency. To handle fluctuations in wireless connectivity and edge resource availability, SparKV further refines offline-generated schedules at runtime to rebalance communication and computation costs. Experiments across diverse datasets, LLMs, and edge devices show that SparKV reduces Time-to-First-Token by 1.3$x-5.1x with negligible impact on response quality, while lowering per-request energy consumption by 1.5x to 3.3x, demonstrating its robustness and practicality for real-world on-device deployment.
