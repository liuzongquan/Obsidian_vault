---
title: "Learn the Effects, Not the Examples: Implicit ICL via Attention Patching"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30690"
tags: ["隐式ICL", "注意力打补丁", "少样本"]
---

# Learn the Effects, Not the Examples: Implicit ICL via Attention Patching

提出Attention-Patching隐式上下文学习，12个分类基准优于隐式基线且接近零样本成本。

[阅读原文](https://arxiv.org/abs/2611.30690)

## 内容

arXiv:2611.30690v1 Announce Type: new
Abstract: In-context learning (ICL) enables language models to adapt to new tasks from demonstrations, but repeatedly including multiple examples increases context length and inference cost. Many existing implicit ICL methods encode demonstrations as fixed vectors, limiting adaptation of the intervention to individual queries and token positions. We propose Attention-Patching, an implicit ICL method that models contextual changes in self-attention outputs through task-specific updates to attention output projections. Using query-answer pairs processed with and without a fixed demonstration set, Attention-Patching fits layer-wise affine transformations from non-contextual attention representations to the demonstration-induced output changes. Across 12 classification benchmarks and four model families, Attention-Patching achieves higher average accuracy than the evaluated implicit ICL baselines while maintaining performance comparable to explicit ICL at near zero-shot inference cost. Further experiments on diverse generation tasks demonstrate its applicability to autoregressive multi-token generation.
