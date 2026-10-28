---
title: "DCKV: Learned Transform Coding of the Prompt KV Cache in Hybrid Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.36950"
tags: ["DCKV", "KV缓存", "变换编码"]
---

# DCKV: Learned Transform Coding of the Prompt KV Cache in Hybrid Language Models

提出端到端训练的KV缓存变换编码器DCKV，在Qwen3.5-2B上以超55倍更少字节存储token，长上下文基准损失至多1.8分。

[阅读原文](https://arxiv.org/abs/2610.36950)

## 内容

arXiv:2610.36950v1 Announce Type: cross
Abstract: Hybrid language models keep a key-value (KV) cache only in their few full-attention layers, but this cache is still the part of a prompt's state that grows with the prompt and that must be stored or moved to reuse it. We present DCKV, a differentiable codec for the KV cache and the first KV-cache codec that is trained end to end. Its transform, its quantizer and its entropy models, which are conditioned on the prompt tokens and on already decoded neighbouring positions, are optimized together against the frozen language model, both for the code length that the entropy models assign and for the change of the model's output. On Qwen3.5-2B, DCKV stores a compressed token in more than 55 times fewer bytes than bf16 at a loss of at most 1.8 points on three long-context benchmarks, and in more than 100 times fewer bytes at a loss of at most 3.6 points.
