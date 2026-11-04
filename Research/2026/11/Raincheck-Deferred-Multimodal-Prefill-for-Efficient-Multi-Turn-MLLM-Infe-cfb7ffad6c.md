---
title: "Raincheck: Deferred Multimodal Prefill for Efficient Multi-Turn MLLM Inference"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.39562"
tags: ["Raincheck", "多模态预填充", "TTFT"]
---

# Raincheck: Deferred Multimodal Prefill for Efficient Multi-Turn MLLM Inference

提出延迟多模态预填充，在解码空余算力中按序补齐未选token，MultiVerse首轮TTFT最多降低24.1%。

[阅读原文](https://arxiv.org/abs/2610.39562)

## 内容

arXiv:2610.39562v2 Announce Type: replace-cross
Abstract: Multi-turn conversations with multimodal large language models (MLLMs) reuse input context, but long multimodal inputs increase time to first token (TTFT). Query-aware hard pruning reduces prefill tokens but permanently excludes information that later questions may require. We propose Raincheck, a framework for deferred multimodal prefill that decouples initial token selection from later information availability. An existing pruning method selects tokens for initial prefill; Raincheck preserves and progressively prefills unselected tokens in source order using unused compute capacity during decode. Unfinished prefill continues after answer return during available scheduling gaps. Attention visibility control and affine state mapping enable context updates after generation begins in full-attention and hybrid recurrent models. Prefill-decode fusion reduces repeated weight reads. We evaluate Qwen3-VL-8B and Qwen3.5-9B with 30% initial multimodal-token retention. Across both models and four pruning methods, Raincheck recovers on average 77.7% and 60.4% of the quality lost to matched hard pruning on MultiVerse and ConvBench, respectively. On MultiVerse, the SGLang implementation reduces mean first-turn TTFT by up to 24.1% relative to full prefill, with less than 0.5% increase in mean time per output token (TPOT).
