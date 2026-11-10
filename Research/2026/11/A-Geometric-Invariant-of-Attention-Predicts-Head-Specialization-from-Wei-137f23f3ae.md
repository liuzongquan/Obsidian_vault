---
title: "A Geometric Invariant of Attention Predicts Head Specialization from Weights Alone"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.12206"
tags: ["注意力不变量", "归纳头", "RoPE"]
---

# A Geometric Invariant of Attention Predicts Head Specialization from Weights Alone

论文推导衡量注意力头与旋转位置编码耦合能力的标量不变量ρ，仅凭权重预测归纳头，四个免偏置RoPE模型上Spearman为-0.55至-0.74。

[阅读原文](https://arxiv.org/abs/2611.12206)

## 内容

arXiv:2611.12206v1 Announce Type: cross
Abstract: Transformers are built with continuous symmetries in the attention mechanism. We derive $\rho$, a scalar invariant that measures each head's capacity to couple to rotary positional encodings. This framework allows us to analyze heads without forward passes, opening a new research direction into data-independent analysis of modern LLMs. Empirically, we find that $\rho$ predicts induction heads, the most-studied circuit type in mechanistic interpretability, with Spearman correlation between $-0.55$ and $-0.74$ across four bias-free RoPE models spanning $135$M to $7$B parameters. As a preliminary proof of concept, we use $\rho$ to apply YaRN to only the top-50% positional heads, which degrades perplexity less than uniform application. Code is available at https://github.com/MPedraBento/rho-invariant.
