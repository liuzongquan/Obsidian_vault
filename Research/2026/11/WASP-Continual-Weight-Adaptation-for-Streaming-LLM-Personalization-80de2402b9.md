---
title: "WASP: Continual Weight Adaptation for Streaming LLM Personalization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30134"
tags: ["WASP", "流式个性化", "LoRA"]
---

# WASP: Continual Weight Adaptation for Streaming LLM Personalization

提出WASP循环框架，用共享超网络从原始交互生成个性化LoRA，实现更新成本与历史长度无关。

[阅读原文](https://arxiv.org/abs/2611.30134)

## 内容

arXiv:2611.30134v1 Announce Type: new
Abstract: Personalized large language models (LLMs) should continually adapt to users' evolving preferences. Yet extracting preference changes from noisy interaction histories while supporting inexpensive updates remains challenging. We introduce WASP (Weight Adaptation for Streaming Personalization), a recurrent framework that captures fine-grained preferences directly from raw user interactions and generates personalized LoRA adapters without expensive per-user optimization. Specifically, WASP achieves this by training a shared hypernetwork that maintains a compact user representation and outputs adapter weights in a single forward pass. As new interactions arrive, WASP updates this representation without reprocessing full interaction history, enabling continual adaptation with per-update costs independent of history length. Experiments on personalization benchmarks and chronological interaction streams show that WASP sustains high-quality personalization over long horizons under fixed compute and storage budgets. Together, these results support efficient streaming personalization and facilitate privacy-preserving on-device deployment.
