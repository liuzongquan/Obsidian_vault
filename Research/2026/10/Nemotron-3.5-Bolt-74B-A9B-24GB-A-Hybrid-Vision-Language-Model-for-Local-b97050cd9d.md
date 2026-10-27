---
title: "Nemotron 3.5 Bolt 74B-A9B 24GB: A Hybrid Vision-Language Model for Local AI"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 86
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.33039"
tags: ["Nemotron 3.5 Bolt", "74B-A9B", "本地部署"]
---

# Nemotron 3.5 Bolt 74B-A9B 24GB: A Hybrid Vision-Language Model for Local AI

发布面向本地Agent负载的混合Mamba-Transformer视觉语言模型Nemotron 3.5 Bolt 74B-A9B，经2比特量化感知蒸馏压至24GB并配投机解码草稿模型。

[阅读原文](https://arxiv.org/abs/2610.33039)

## 内容

arXiv:2610.33039v1 Announce Type: new
Abstract: We introduce Nemotron 3.5 Bolt 74B-A9B 24GB, a hybrid Mamba-Transformer vision-language model that optimizes speed and intelligence per GB of memory used for local agentic workloads. Derived from the Nemotron 3.5 Super VL 120B-A12B model family, Nemotron 3.5 Bolt 74B-A9B 24GB combines Star Elastic compression with 2-bit Quantization-Aware Distillation for memory-constrained deployment. The model is optimized for reasoning, agentic tool use, and web & terminal interactions. We also trained a LiLiCorr speculative drafter that is released alongside the model to reach our target inference speed. The resulting model achieves a higher accuracy than leading models with similar memory footprints and speed across many benchmarks for general agentic capabilities (e.g., GDPVal v2), web browsing (e.g., BrowseComp), and terminal use (e.g., Terminal-Bench 2.1), with a relatively high TPS of 84 on RTX Spark that is comparable to models with much lower active parameter counts and more than sufficient for long-horizon agentic applications.
