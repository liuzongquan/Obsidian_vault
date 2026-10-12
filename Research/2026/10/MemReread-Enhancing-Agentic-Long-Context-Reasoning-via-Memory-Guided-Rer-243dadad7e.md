---
title: "MemReread: Enhancing Agentic Long-Context Reasoning via Memory-Guided Rereading"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.10268"
tags: ["MemReread", "长上下文", "记忆重读"]
---

# MemReread: Enhancing Agentic Long-Context Reasoning via Memory-Guided Rereading

提出MemReread，通过记忆引导重读和强化学习提升智能体长上下文推理，MemReread-4B在2WikiMultiHopQA超越DeepSeek-V4-Pro。

[阅读原文](https://arxiv.org/abs/2605.10268)

## 内容

arXiv:2605.10268v2 Announce Type: replace-cross
Abstract: Long-context reasoning tasks have motivated agent-memory approaches that process document chunks sequentially while maintaining a dynamically updated memory, avoiding the quadratic complexity of standard attention. Existing methods often rely on retrieval to recover information discarded during memory overwriting, but remain vulnerable to evidence loss during memory formation and interference from invalid queries. To overcome these limitations, we propose MemReread. Built upon streaming reading, it circumvents intermediate retrieval, triggering question decomposition and targeted rereading when the final memory is insufficient. By recovering indirect evidence that may have been prematurely discarded, MemReread enables non-linear reasoning while preserving the logical flow of document comprehension. We further introduce a reinforcement learning framework that improves length extrapolation and adaptively determines the number of rereading passes according to task complexity, enabling flexible control of computational overhead. Our MemReread-4B outperforms strong baselines on long-context reasoning tasks (e.g., +1.6pp v.s. DeepSeek-V4-Pro on 2WikiMultiHopQA) while maintaining linear time complexity with respect to context length.
