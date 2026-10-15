---
title: "Speculative Sampling in Interactive Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.20556"
tags: ["推测采样", "交互视频生成", "双向窗口"]
---

# Speculative Sampling in Interactive Video Generation

提出推测采样策略，用噪声潜在填充扩展建模窗口并缓存复用预测，消除分块边界带来的等待时间下界。

[阅读原文](https://arxiv.org/abs/2610.20556)

## 内容

arXiv:2610.20556v1 Announce Type: new
Abstract: Interactive video generation commonly relies on small bidirectional chunks to reduce response latency. Yet our preliminary experiments show that larger chunks improve video quality and better utilize GPU parallelism, allowing more latents to be sampled with only a modest increase in sampling time. Motivated by these observations, we propose Speculative Sampling, a strategy that combines the modeling power of large bidirectional windows with the low-latency interaction of small ones. It expands the modeling window by appending noise latents as padding and caches the resulting predictions for reuse when the condition remains unchanged. Predictions are delivered incrementally, while the uncommitted future remains replaceable. Our latency analysis shows that this removes the waiting-time lower bound imposed by chunk boundaries, shifting the optimization focus from reducing chunk size to accelerating per-chunk sampling. Bidirectional window size thus becomes a decision variable for jointly optimizing visual quality and sampling time, rather than a necessary constraint on low-latency interaction. This opens a path to serving large bidirectional models in interactive streaming systems without complex streaming post-training.
