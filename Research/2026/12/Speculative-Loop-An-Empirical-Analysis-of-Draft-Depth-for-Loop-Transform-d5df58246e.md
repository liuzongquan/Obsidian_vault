---
title: "Speculative Loop: An Empirical Analysis of Draft Depth for Loop Transformers"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00989"
tags: ["Speculative Loop", "循环Transformer", "推测解码"]
---

# Speculative Loop: An Empirical Analysis of Draft Depth for Loop Transformers

分析循环Transformer的原生推测解码，报告vLLM平均加速1.83-1.93倍。

[阅读原文](https://arxiv.org/abs/2612.00989)

## 内容

arXiv:2612.00989v1 Announce Type: cross
Abstract: Loop Transformers reuse a shared block to increase computation per token, but every iteration lengthens autoregressive decoding. This report examines draft depth in native self-speculation: fewer loop iterations produce proposals, and standard full-depth verification preserves the target output distribution. We document this procedure in Speculative Loop and analyze its cost per emitted token. Joint loop depth and draft window examinations on Huginn show that additional draft iterations can retain longer prefixes while reducing throughput. Across three released checkpoints and four public benchmarks, mean vLLM speedups are $1.85\times$ on Huginn, $1.93\times$ on Parcae, and $1.83\times$ on Ouro using full-recomputation verification, with target depths from $4$ to $32$. We also evaluate a PyTorch implementation and give a sufficient condition for reusing draft states. On Huginn's HumanEval and MT-Bench workloads, the trained EAGLE-1 drafter is faster than native drafting at depth $8$, despite the native drafter retaining longer prefixes without additional parameters or training. The results characterize how draft depth, draft window size, and workload affect the cost of native drafting.
