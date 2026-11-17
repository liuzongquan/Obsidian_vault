---
title: "Latent Bridge: Asking for Help Without Words"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21301"
tags: ["POND", "Prefill-Only", "KV缓存"]
---

# Latent Bridge: Asking for Help Without Words

论文提出POND仅用大模型prefill、小模型解码，通过可训练桥接注入KV，在推理与代码任务提升小模型。

[阅读原文](https://arxiv.org/abs/2611.21301)

## 内容

arXiv:2611.21301v1 Announce Type: new
Abstract: Text-based model collaboration requires a large model to generate intermediate responses before a smaller model can use its guidance, adding large-model decoding cost to inference. We introduce POND (Prefill-Only, No-Decode), a method that uses a frozen large sender for prefill and a small receiver for all autoregressive decoding. A trainable bridge maps the sender's hidden states to additional attention keys and values, allowing the receiver to use these representations throughout generation. POND also supports periodic review, in which the sender processes the receiver's partial response and updates its guidance through additional prefill passes while preserving the receiver's existing KV cache. Across reasoning and coding benchmarks, POND improves receiver performance with senders from different model families. In particular, GLM-5.3 provides gains comparable to those of Qwen3.8-Max when paired with a Qwen receiver, supporting the effectiveness of representation transfer between independently trained model families. POND further demonstrates its ability to generalize across domains. When trained on math and coding tasks, it transfers directly to general knowledge tasks without additional domain-specific training. These results demonstrate that large frontier model prefill representations can improve small-model generation without requiring large-model autoregressive decoding.
