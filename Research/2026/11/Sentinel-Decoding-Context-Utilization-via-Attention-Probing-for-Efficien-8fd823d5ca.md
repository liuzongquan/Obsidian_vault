---
title: "Sentinel: Decoding Context Utilization via Attention Probing for Efficient LLM Context Compression"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2505.23277"
tags: ["Sentinel", "上下文压缩", "注意力探针"]
---

# Sentinel: Decoding Context Utilization via Attention Probing for Efficient LLM Context Compression

Sentinel用跨层跨头带符号线性读出学习句子效用，0.5B骨干在长上下文任务超越全上下文。

[阅读原文](https://arxiv.org/abs/2505.23277)

## 内容

arXiv:2505.23277v4 Announce Type: replace-cross
Abstract: Retrieved contexts are often long, noisy, and redundant, motivating query-aware compression before answer generation. Native attention provides signals for context selection, but heterogeneous head behaviors complicate their direct aggregation into sentence-utility scores. We introduce Sentinel, a sentence-level compressor that learns to combine these signals through a signed linear readout across layers and heads. Only the readout is trained using existing QA evidence annotations, while the backbone remains frozen and sentence scoring requires no autoregressive generation. Across twelve LongBench tasks, Sentinel with a 0.5B backbone outperforms Full Context on multiple tasks under a 2,000-token budget with each of three readers: Qwen2.5-7B-Instruct, Llama-3.1-8B-Instruct, and DeepSeek V4.1 Flash. Despite English-only QA supervision, the same readout transfers to Chinese tasks without task-specific retraining. Length-stratified profiling further shows lower compression latency and GPU memory usage than LLMLingua-2 and CPC.
