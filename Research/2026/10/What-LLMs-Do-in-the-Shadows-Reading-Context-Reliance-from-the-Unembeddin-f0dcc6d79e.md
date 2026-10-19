---
title: "What LLMs Do in the Shadows: Reading Context Reliance from the Unembedding Dark Space"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.23182"
tags: ["DarkLens", "上下文依赖", "单次前向"]
---

# What LLMs Do in the Shadows: Reading Context Reliance from the Unembedding Dark Space

论文提出DarkLens，用隐藏状态暗空间占比单次前向检测上下文依赖型幻觉。

[阅读原文](https://arxiv.org/abs/2610.23182)

## 内容

arXiv:2610.23182v1 Announce Type: new
Abstract: Detecting faithfulness hallucinations in large language models (LLMs) is crucial for their safe deployment in high-stakes domains. Recent approaches address this by contrasting contextual against parametric knowledge utilization, yet measuring context reliance typically demands noticeable overhead, such as materializing attention maps, running additional forward passes, or training auxiliary probes. In this work, we show that context reliance can be estimated by projecting hidden states onto the dark space - directions that compose weakly with the unembedding matrix. Beyond its recognized function as an initial-token attention sink, we show that this subspace actively mediates context processing, and that its share of hidden-state norm - termed the Dark Matter Ratio (DMR) - provides a direct score of context utilization. Pairing DMR with a parametric knowledge score yields DarkLens, a lightweight faithfulness detector operating strictly within a single forward pass. Evaluated across three QA and summarization benchmarks on six open-weight LLMs (4B-13B parameters), DarkLens matches or outperforms a wide range of baselines without requiring extra forward passes or probe training.
