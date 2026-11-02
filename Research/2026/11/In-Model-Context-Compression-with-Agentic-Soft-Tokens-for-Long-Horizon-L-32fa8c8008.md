---
title: "In-Model Context Compression with Agentic Soft Tokens for Long-Horizon LLM Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41291"
tags: ["软Token压缩", "长程Agent", "Gated DeltaNet"]
---

# In-Model Context Compression with Agentic Soft Tokens for Long-Horizon LLM Agents

提出免训练Agentic软Token压缩，用GDN注意力携带已吸收上下文，长程任务注意力对最多减少50.68%且精度不降。

[阅读原文](https://arxiv.org/abs/2610.41291)

## 内容

arXiv:2610.41291v1 Announce Type: cross
Abstract: Long-horizon LLM agents play an important role in solving complex and sustained tasks, with ever-growing interaction contexts. However, these accumulated contexts will raise substantial computational cost and obscure key decision-relevant evidence. Existing methods typically train external compressors or context-management agents to rewrite context as shorter hard-token sequences, but such external selection may not align with the LLM's evolving representation and is necessarily lossy. In this paper, we introduce Agentic Soft-Token Compression (ASTC), a training-free compression method using soft tokens within LLM agent for long-horizon tasks. Specifically, ASTC uses the model's native recurrent dynamics to determine the already absorbed information, leveraging the commonly-used hybrid Gated Delta Network (GDN)-attention. It then carries this information forward as agentic soft tokens while retaining exact values as hard tokens. The resulting compact sequence reduces later-layer computation and yields reusable KV caches, extending the savings across the agent's trajectory. Extensive experiments on long-horizon tasks show that ASTC matches or exceeds the uncompressed agent's accuracy with up to 50.68% fewer end-to-end Attention Pairs, while trained compressors require 15.4 to 103.7 times more Attention Pairs per successful task. These findings highlight agentic soft tokens as a model-native way to carry absorbed context forward as the task representation evolves.
