---
title: "LoopFill: Pipelined Multi-Token Speculative Decoding for Looped Transformers"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.19649"
tags: ["LoopFill", "推测解码", "Looped Transformer"]
---

# LoopFill: Pipelined Multi-Token Speculative Decoding for Looped Transformers

提出免训练推测解码算法LoopFill，合并后缀草稿与浅层预测，在Ouro-2.6B上平均加速5.85倍。

[阅读原文](https://arxiv.org/abs/2611.19649)

## 内容

arXiv:2611.19649v1 Announce Type: cross
Abstract: Looped Transformers improve parameter efficiency by repeatedly applying the same Transformer layers. During autoregressive decoding, however, generating each token requires several sequential passes through these layers, leading to high decoding latency. Pipelined self-speculative methods use shallow-loop predictions to process tokens at different loops in the same batch, but each token must reach the drafting depth before the next can enter the pipeline. We introduce LoopFill, a training-free speculative decoding algorithm for looped LLM that combines multi-token suffix drafts with shallow-loop predictions in a single draft tree. Both drafters contribute to one tree, so a suffix lookup can immediately extend a shallow prediction and several future tokens can enter the pipeline together. The shared block computes the highest-scoring draft candidates at different loop depths in one batch, and full-depth verification preserves the model's autoregressive output distribution. Across seven benchmarks, LoopFill's average speedup over greedy autoregressive decoding is $5.85\times$ on Ouro-2.6B and $5.13\times$ on Huginn-3.5B. The speedups exceed those of LoopAhead, the strongest baseline, by \(40\%\) on Ouro-2.6B and \(25\%\) on Huginn-3.5B.
