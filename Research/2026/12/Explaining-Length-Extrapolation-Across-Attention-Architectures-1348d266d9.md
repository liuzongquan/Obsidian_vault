---
title: "Explaining Length Extrapolation Across Attention Architectures"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40623"
tags: ["长度外推", "注意力架构", "位置编码"]
---

# Explaining Length Extrapolation Across Attention Architectures

联合分析位置泛化、注意力熵稳定与证据检索准确率，解释不同注意力架构在训练窗外的检索差异。

[阅读原文](https://arxiv.org/abs/2611.40623)

## 内容

arXiv:2611.40623v1 Announce Type: new
Abstract: Long-context modeling supports document understanding and long-horizon interaction. Selective access to the key-value cache offers one way to process very long contexts, with recent methods enabling retrieval far beyond the training window. However, poor length generalization in attention limits the context length over which models can reliably retrieve information. Although prior work has improved extrapolation through positional encoding, attention scaling, and sparse retrieval, some methods remain limited in range. What enables some attention architectures to retrieve evidence reliably far beyond the training window remains unclear. Through controlled comparisons of positional encodings and attention architectures, we jointly analyze positional generalization, attention entropy stability, and evidence retrieval accuracy to explain the observed extrapolation gaps. First, our probes suggest that a model without explicit positional encoding can still overfit to absolute-position patterns learned within the training window. Second, we find that architectures using the same positional encoding can maintain similarly stable attention entropy yet differ sharply in how highly they rank the required evidence. Third, our comparisons within a single architecture show that changing the positional encoding affects both entropy drift and evidence ranking at longer lengths. These findings explain how positional generalization, attention stability, and evidence selection jointly support reliable retrieval far beyond the training window.
