---
title: "StreamDLM: Streaming Video Understanding with Diffusion Large Language Model"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38688"
tags: ["StreamDLM", "块扩散", "流式视频理解"]
---

# StreamDLM: Streaming Video Understanding with Diffusion Large Language Model

提出首个块扩散视觉语言模型StreamDLM用于流式视频理解，在主动响应与实时交互上取得SOTA，首字延迟更低。

[阅读原文](https://arxiv.org/abs/2611.38688)

## 内容

arXiv:2611.38688v2 Announce Type: replace
Abstract: Streaming video understanding requires continuously perceiving ongoing events and interacting with users as frames arrive. To achieve low-latency response generation, diffusion language models (DLMs) offer a compelling parallel alternative to sequential autoregressive (AR) decoding. In this paper, we introduce StreamDLM, the first block-diffusion vision-language model for streaming video understanding. To decide response timing, pre-answer gating separates response control from answer denoising via a gating step with class-balanced supervision. To maintain context consistency, blockwise context management freezes the context within each block, refreshes it across blocks, and compresses and evicts older history. To train efficiently over long-horizon streams, shared context packing packs multiple blocks over a de-duplicated shared KV prefix, reducing computational redundancy. Across streaming benchmarks, StreamDLM achieves state-of-the-art performance in proactive response, real-time interaction, and historical question answering, with lower first-output latency and higher throughput than autoregressive streaming models.
