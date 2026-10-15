---
title: "FOLD: Position-Free Far Memory with Local Order for Long-Context Speculative Decoding"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.20392"
tags: ["FOLD", "投机解码", "长上下文"]
---

# FOLD: Position-Free Far Memory with Local Order for Long-Context Speculative Decoding

提出免训练方法FOLD，将远距离条目作为共享位置的远记忆，长上下文投机解码加速比最高从2.08倍升至4.22倍。

[阅读原文](https://arxiv.org/abs/2610.20392)

## 内容

arXiv:2610.20392v1 Announce Type: new
Abstract: Speculative decoding accelerates LLM generation through lightweight drafting and parallel verification. It is particularly promising for long inputs, where KV-cache access costs can be amortized over multiple accepted tokens. Yet most drafters are trained on short sequences and degrade on long inputs, while long-context training is costly. Existing training-free approaches restrict the context window, rescale positions, or augment recent context with retrieved distant entries. Drafters, however, read target hidden states that already encode contextual and positional information, and their lightweight architecture makes full-history attention affordable. We propose FOLD, a training-free method that preserves exact local positions and treats all distant entries as far memory at a shared position. To counter attention dilution as the memory grows, we sharpen attention within it to emphasize relevant entries while separately controlling its total weight relative to the local window. Across six target-drafter pairs and diverse benchmarks of up to 256K tokens, FOLD predominantly delivers the highest speedup, with the best case more than doubling the speedup over autoregressive decoding, from 2.08$\times$ to 4.22$\times$.
