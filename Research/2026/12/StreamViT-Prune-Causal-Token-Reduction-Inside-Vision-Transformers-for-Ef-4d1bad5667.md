---
title: "StreamViT-Prune: Causal Token Reduction Inside Vision Transformers for Efficient Streaming Video-LLMs"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05508"
tags: ["SVP", "视频LLM", "token剪枝"]
---

# StreamViT-Prune: Causal Token Reduction Inside Vision Transformers for Efficient Streaming Video-LLMs

提出免训练StreamViT-Prune，在ViT内部按注意力重要性与时序新颖性剪枝，降低流式视频LLM编码开销。

[阅读原文](https://arxiv.org/abs/2612.05508)

## 内容

arXiv:2612.05508v1 Announce Type: new
Abstract: Streaming video large language models (Video-LLMs) encode every arriving frame through all ViT layers, making visual encoding a bottleneck in online inference. Recent methods reduce this cost inside the ViT by reusing features from earlier frames, but a reused feature may no longer match the current frame. We introduce StreamViT-Prune (SVP), a training-free framework that performs causal token pruning inside the ViT. Since visual information from previous frames is already maintained in the streaming context, only tokens that are important within the current frame or novel relative to recent frames require further encoding. At selected ViT layers, SVP therefore scores tokens by attention importance and temporal novelty, retaining the top-scoring ones and progressively shortening the sequence processed by later layers. After the multimodal projector, spatial-aware weighted pooling reduces the retained candidates to the final LLM token budget while preserving spatial coverage. Across five benchmarks and two Video-LLM backbones, SVP achieves state-of-the-art average accuracy among training-free token compression methods at every tested budget. At a 10% token budget on LLaVA-OneVision-7B, it reduces visual GFLOPs by 23.5% and ViT encoding latency by 18.4%.
