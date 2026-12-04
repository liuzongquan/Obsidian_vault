---
title: "CoTAC: Codec-Prior-Guided Token Triage and Compression for Streaming Video Understanding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05248"
tags: ["CoTAC", "流式视频理解", "KV缓存压缩"]
---

# CoTAC: Codec-Prior-Guided Token Triage and Compression for Streaming Video Understanding

提出严格因果、免训练即插即用的CoTAC，用编解码先验引导帧采样与KV缓存压缩，6K预算下TTFT最高降26.4%，StreamingBench达81.96%。

[阅读原文](https://arxiv.org/abs/2612.05248)

## 内容

arXiv:2612.05248v1 Announce Type: cross
Abstract: Multimodal large language models (MLLMs) have made substantial progress in video understanding. However, continuously accumulated visual tokens in streaming inputs create growing computation and memory costs. Most existing streaming methods typically select or compress tokens only after visual encoding or prefill, leaving substantial frontend overhead during online inference. Recent studies have explored codec priors, which naturally encode the spatiotemporal redundancy of videos, but these methods often require costly training and are rarely designed for causal streaming scenarios. To address these limitations, we propose CoTAC (Codec-Prior-Guided Token Triage and Compression for Streaming Video Understanding), a strictly causal, training-free, and plug-and-play framework that uses codec priors to guide sampling, token triage, and KV cache compression. Specifically, CoTAC adaptively samples frames according to their coding costs: all I-frames are retained as scene anchors, whereas P-frames are sampled densely in rapidly changing segments and sparsely in static segments. It then uses macroblock-level motion vectors to classify visual tokens into dynamic, static details, and background. Finally, CoTAC applies type-aware KV cache compression to remove spatiotemporal redundancy from both static and dynamic memories. This design maintains bounded memory usage for video streams of arbitrary length. Under the same 6K KV cache budget, CoTAC reduces peak GPU memory by up to 8.3% and time to first token (TTFT) by up to 26.4% compared with the most efficient competing method in our evaluation. It further achieves a steady-state real-time factor of 0.429 and strong accuracy among training-free methods, reaching 81.96% on StreamingBench and 62.32% on OVO-Bench.
