---
title: "Beyond State Capacity: Why Retrieval Breaks in Mamba"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19709"
tags: ["Mamba检索", "相关性信号", "门控机制"]
---

# Beyond State Capacity: Why Retrieval Breaks in Mamba

研究查询前置的检索场景，发现Mamba落后于Transformer并非仅因状态容量，而是相关性信号随深度缓慢出现、关键层门控尚未与其对齐。

[阅读原文](https://arxiv.org/abs/2610.19709)

## 内容

arXiv:2610.19709v1 Announce Type: new
Abstract: Mamba models underperform Transformers on in-context retrieval. This gap is usually attributed to Mamba's fixed-size recurrent state, which loses information as the context grows. We challenge this assumption by focusing on query-first retrieval, a setup in which the query precedes the context and state capacity should not be the binding constraint. We show that even in this setting Mamba lags substantially behind Transformers, despite its selection mechanism, which was designed to distinguish relevant content from distractors. We then demonstrate that the Mamba selection gates have sufficient control over the state updates to influence the model output: intervening on specific gates alone can swing accuracy between extremes. However, as gates are input-dependent, they require the incoming token's representation to encode its relevance to the query. We therefore probe token representations across layers, and find that the relevance signal emerges only gradually with model depth, and that the gates begin to reflect it only several layers deeper. Crucially, we find that gates in retrieval-critical layers are not yet aligned with relevance. The selection mechanism is thus expressive enough to solve the task, but it commonly operates on a relevance signal that has not yet arrived. Mamba's retrieval bottleneck therefore extends beyond state capacity: even when capacity is sufficient, the delayed emergence of relevance information across depth often prevents successful retrieval.
