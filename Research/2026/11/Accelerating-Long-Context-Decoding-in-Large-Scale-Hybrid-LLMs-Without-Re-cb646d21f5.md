---
title: "Accelerating Long-Context Decoding in Large-Scale Hybrid LLMs Without Retraining"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 84
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06133"
tags: ["混合LLM", "长上下文解码", "免训练加速"]
---

# Accelerating Long-Context Decoding in Large-Scale Hybrid LLMs Without Retraining

免训练组合稀疏注意力加速混合LLM长上下文解码，256k上下文最高2.23倍且保持21数据集精度。

[阅读原文](https://arxiv.org/abs/2611.06133)

## 内容

arXiv:2611.06133v1 Announce Type: new
Abstract: The full-attention layers of large language models (LLMs) make every generated token more expensive than the previous one, slowing models down on long-context tasks. Hybrid models reduce this cost by replacing most full-attention layers with linear-attention layers, but the first still dominate decoding at long contexts. We accelerate these remaining layers without any training or weight changes using combined sparse attention: each layer attends to a sliding window of recent tokens, a pinned prefix, and a fixed budget of most relevant tokens in the context. The window size and budget are found on a per-layer basis using a multi-objective search algorithm. Across six hybrid models from three families, from 4B to 397B parameters, the selected configurations preserve their baseline model's accuracy on 21 long-context datasets. Decoding 64k/256k tokens becomes up to 1.26x/2.22x faster on Qwen3.5-4B, 1.20x/2.23x on Qwen3.5-122B-A10B, and 1.16x/2.06x on Ornith-1.0-397B.
