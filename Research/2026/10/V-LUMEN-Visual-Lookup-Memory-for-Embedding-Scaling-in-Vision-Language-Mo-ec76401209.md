---
title: "V-LUMEN: Visual Lookup Memory for Embedding Scaling in Vision-Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.37019"
tags: ["V-LUMEN", "视觉查找记忆", "Qwen3-VL"]
---

# V-LUMEN: Visual Lookup Memory for Embedding Scaling in Vision-Language Models

提出V-LUMEN为VLM构建视觉查找记忆，通过离散码本、空间哈希与文本条件调制扩展容量；在五个推理基准提升冻结Qwen3-VL-2B。

[阅读原文](https://arxiv.org/abs/2610.37019)

## 内容

arXiv:2610.37019v1 Announce Type: cross
Abstract: Embedding-level scaling expands the capacity of language models through lookup-based memory rather than by increasing model depth, width, or dense computation. Extending this idea to vision-language models (VLMs) is challenging because visual features are continuous, spatially structured, and query-dependent, unlike discrete text tokens that naturally support n-gram lookup. We introduce V-LUMEN, a visual lookup memory for VLMs. V-LUMEN discretizes visual features with a frozen codebook, builds spatially aware memory keys through spatial aggregation-based hashing, and modulates them with text-conditioned relevance signals; all addressing is non-parametric, and the retrieved embeddings are fused into the backbone through a gated residual pathway. On five reasoning-intensive benchmarks, V-LUMEN substantially improves a frozen Qwen3-VL-2B backbone and transfers zero-shot to three benchmarks whose images are disjoint from the training data. At a matched parameter budget, moving part of a LoRA or MoE adapter's capacity into V-LUMEN preserves accuracy on two backbones, indicating that external visual memory is an independent capacity axis rather than a stronger adaptation method. Because lookup cost is constant in table size and incurred only once at prefill, this capacity grows in storage rather than in per-token compute. Code is available at https://github.com/miso-choi/V-Lumen.
