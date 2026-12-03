---
title: "Recurloop Transformer: Superposition Across Depth and Tokens"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 86
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03907"
tags: ["Recurloop", "权重复用", "FLOP效率"]
---

# Recurloop Transformer: Superposition Across Depth and Tokens

论文提出Recurloop Transformer，融合深度循环与跨token循环，在113M-1.3B参数下实现最高2.39倍FLOP效率提升。

[阅读原文](https://arxiv.org/abs/2612.03907)

## 内容

arXiv:2612.03907v1 Announce Type: new
Abstract: Scaling large language models has relied on growing parameters, data, and compute together, leaving open how far efficiency can be pushed at fixed parameter count, in both finite-data and fresh-data regimes. A natural route is superposition, reusing shared weights for multiple computation steps along the two orthogonal dimensions of autoregressive modeling. Vertical depth loops iterate shared layers within each token, while horizontal cross-token loops pass each position's final state to the next token. Unifying both promises compounding gains, yet naive single-stream composition creates a representational conflict between token identity and carried history, trailing a plain Looped baseline at matched compute. Guided by ablations and mechanistic analysis, we introduce the Recurloop Transformer, combining gated RMS-rescaled feedback, asymmetric two-stream multiplexing, and a periodic multi-pass schedule, where preserving an unperturbed token pathway enables cleaner information fusion between current tokens and carried history. Across 113M-1.3B parameters, Recurloop outperforms standard and looped baselines at every scale under matched tokens and FLOPs, delivering up to 2.39x FLOP efficiency (2.0x without data repetition), higher effective dense capacity, and 1.64x-1.85x H100 wall-clock training speedups. At 1.3B, Recurloop also achieves substantially stronger entity tracking and scratchpad-free code execution while surpassing Qwen3.5-2B-Base on the ten-task mean and all four math and coding benchmarks. Full-prefix decoding with Parallel KV caching aligns inference with training, adding +7.6 points at 1.3B while retaining 87%-93% of single-pass decode speed. We release all models, data, and code.
