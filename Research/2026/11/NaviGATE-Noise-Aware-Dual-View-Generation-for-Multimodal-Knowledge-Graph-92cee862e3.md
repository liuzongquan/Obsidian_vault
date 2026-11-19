---
title: "NaviGATE: Noise-Aware Dual-View Generation for Multimodal Knowledge Graph Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24552"
tags: ["NaviGATE", "多模态知识图谱", "噪声感知"]
---

# NaviGATE: Noise-Aware Dual-View Generation for Multimodal Knowledge Graph Reasoning

论文提出NaviGATE噪声感知生成框架，用双视图指令微调与结构约束解码做多模态知识图谱推理。

[阅读原文](https://arxiv.org/abs/2611.24552)

## 内容

arXiv:2611.24552v1 Announce Type: new
Abstract: Multimodal knowledge graph reasoning (MKGR) aims to infer missing facts by jointly exploiting relational structures, textual descriptions, and visual evidence. Existing embedding-based methods effectively capture graph topology, but their fixed multimodal representations are less effective for query-specific fine-grained semantic reasoning, while generation-based methods are vulnerable to noisy retrieval and may produce invalid entities. To address these challenges, we propose NaviGATE, a noise-aware generative framework for MKGR. NaviGATE first aligns graph-derived structural representations with textual semantics, then performs structure-aware internal knowledge activation by fine-tuning the multimodal language model with multimodal entity summaries and injected structural tokens. In the noise-aware dual-view instruction tuning stage, NaviGATE jointly optimizes retrieval-free and retrieval-aware views: reliable retrieved candidates are reinforced through contrastive logit sharpening, while misleading candidates are suppressed through parametric consistency distillation. In inference, structure-constrained decoding restricts generation to valid entities in the target knowledge graph. Experiments on standard benchmarks show that NaviGATE consistently outperforms strong unimodal, multimodal, and generation-based baselines, and remains robust under noisy retrieval scenarios.
