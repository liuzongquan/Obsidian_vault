---
title: "To Reason but Not to Stop: Understanding and Recovering Pruned Large Reasoning Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19934"
tags: ["TGAS", "剪枝推理模型", "激活引导"]
---

# To Reason but Not to Stop: Understanding and Recovering Pruned Large Reasoning Models

发现剪枝大推理模型退化主要源于无法终止，提出免训练激活引导方法TGAS提升终止率与整体准确率。

[阅读原文](https://arxiv.org/abs/2610.19934)

## 内容

arXiv:2610.19934v1 Announce Type: new
Abstract: Weight pruning can degrade the accuracy of large reasoning models (LRMs), yet it remains unclear whether it damages reasoning itself. We find that much of this degradation stems from a failure to stop rather than to reason. As sparsity increases, pruned LRMs increasingly fail to terminate within the token budget, often after the correct answer has appeared in their reasoning, instead falling into repetitive loops, even though they still recognize where the dense model would stop. We further find that the hidden-state difference between terminating and looping continuations is consistent across pruned checkpoints, suggesting a shared direction associated with committing to an answer. Building on this, we propose Termination-Guided Activation Steering (TGAS), a training-free method that adds this direction to the residual stream at inference time. Across six LRMs, three pruning pipelines, and math and code benchmarks, TGAS improves termination and overall accuracy while reducing repetitive reasoning and generation length, showing that this failure is actionable.
