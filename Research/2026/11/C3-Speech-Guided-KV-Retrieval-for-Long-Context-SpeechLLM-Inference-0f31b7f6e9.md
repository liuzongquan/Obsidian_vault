---
title: "C3: Speech-Guided KV Retrieval for Long-Context SpeechLLM Inference"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.00333"
tags: ["C3", "KV检索", "SpeechLLM"]
---

# C3: Speech-Guided KV Retrieval for Long-Context SpeechLLM Inference

提出C3方法，利用音频注意力特性进行KV检索，提升长上下文语音LLM推理效率并降低显存带宽。

[阅读原文](https://arxiv.org/abs/2611.00333)

## 内容

arXiv:2611.00333v1 Announce Type: cross
Abstract: Speech language models encode audio at a much higher rate than text, causing the KV cache to dominate the memory, bandwidth, and decoding cost of long-form generation. KV retrieval can reduce per-step access by attending to only a query-dependent subset of the cache, but existing methods are designed primarily for text and do not account for the structure of audio attention. We first show that retrieval errors may compound autoregressively into generation drift. We then analyze full audio attention during long-form generation and identify three properties relevant to retrieval: unequal attention concentration across query heads, non-contiguous audio support, and temporal continuity across decoding steps. Guided by these observations, we propose $C^3$(Cluster-Compete-Compete), which organizes audio KVs in a hierarchical key-space index, lets query heads sharing a KV head compete for a common retrieval budget, and adaptively reallocates retrieval resolution through paired split-merge updates. Across long-form speech recognition, translation, and summarization on four SpeechLLMs, $C^3$ achieves the strongest overall performance among retrieval methods under comparable final-KV access budgets, with particularly large gains in the tight-budget regime, while improving long-context decoding efficiency and accelerator-memory scaling.
