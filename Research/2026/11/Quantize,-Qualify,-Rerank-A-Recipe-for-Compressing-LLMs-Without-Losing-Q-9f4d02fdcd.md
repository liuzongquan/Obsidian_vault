---
title: "Quantize, Qualify, Rerank: A Recipe for Compressing LLMs Without Losing Quality"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18587"
tags: ["gemma-3-12b", "量化压缩", "MetricX24"]
---

# Quantize, Qualify, Rerank: A Recipe for Compressing LLMs Without Losing Quality

WMT26模型压缩赛道上量化gemma-3-12b，int8/fp8无显著损失，int4留有残差，并加reranker提升质量。

[阅读原文](https://arxiv.org/abs/2611.18587)

## 内容

arXiv:2611.18587v1 Announce Type: cross
Abstract: Compressing large language models lowers serving cost, but a single automatic metric may miss quality loss. For the WMT26 Model Compression constrained track, we compress google/gemma-3-12b-it (24.4 GB in bf16) for three translation directions on one H100. Paired bootstrap analysis exposes metric disagreement on 4-bit quantization; guided by WMT24 human meta-evaluation, we use MetricX24-XXL as primary and CometKiwi-XXL as a cross-check. Removing the unused vision stack and non-task vocabulary and using int8 weights or fp8 activations causes no resolved loss, whereas int4 leaves a small residual. QLoRA healing overfits its calibration domain. A Cometoid best-of-4 reranker at $T=0.3$ improves both the 8-bit and 4-bit systems under WMT25 test set. On post-submission WMT26, both remain competitive with bf16 under reference-free metrics; the small difference between the reranked variants is treated as noise.
