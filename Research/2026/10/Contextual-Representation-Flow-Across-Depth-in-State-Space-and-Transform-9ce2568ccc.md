---
title: "Contextual Representation Flow Across Depth in State-Space and Transformer Architectures"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2510.06640"
tags: ["状态空间模型", "表示流", "长上下文"]
---

# Contextual Representation Flow Across Depth in State-Space and Transformer Architectures

对比21个预训练模型，揭示SSM与Transformer跨深度上下文表示流的差异。

[阅读原文](https://arxiv.org/abs/2510.06640)

## 内容

arXiv:2510.06640v3 Announce Type: replace
Abstract: State Space Models (SSMs) have emerged as efficient, linear-time alternatives to Transformer-Based Models (TBMs) for long-context processing. However, their different mechanisms raise an important question: how does contextual representation flow across depth differ between these model families and their hybrids? We examine this question across twenty-one pretrained models, combining token-wise spectral diversity, layer-wise variation on seven datasets, and answer-location probing on two retrieval tasks. This joint analysis reveals that TBMs retain most of their token diversity at the output, whereas SSMs reach richer intermediate diversity but retain less of it on average, with late-layer compression. Comparisons with reinitialized weights reveal that these profiles depend on pretrained weights, while hybrids combine strong answer-location accessibility with architecture-dependent geometry, showing that high accessibility need not require the steadiest representation flow. Finally, we conduct theoretical case studies connecting these contrasts to mechanism-level differences: query-time token mixing in TBMs, repeated recurrent updates in SSMs, and preserved attention updates in hybrids.
