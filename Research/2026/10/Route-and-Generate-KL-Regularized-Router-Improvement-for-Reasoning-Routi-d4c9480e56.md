---
title: "Route-and-Generate: KL-Regularized Router Improvement for Reasoning Routing in LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30351"
tags: ["推理路由", "GRPO", "KL正则"]
---

# Route-and-Generate: KL-Regularized Router Improvement for Reasoning Routing in LLMs

提出Rouge框架，用KL正则的路由策略按输入难度分配推理预算，兼顾准确率与效率。

[阅读原文](https://arxiv.org/abs/2610.30351)

## 内容

arXiv:2610.30351v1 Announce Type: new
Abstract: Large language models often apply complex reasoning indiscriminately, leading to overthinking on simple tasks and underthinking on harder ones. We present Route-and-Generate (Rouge), a hierarchical training framework that enables LLMs to adaptively decide when and how much reasoning is required for each input. Our approach decouples reasoning effort allocation from answer generation by introducing a routing policy that allocates a fixed sampling budget across multiple reasoning formats, while the base model is optimized with GRPO using per-sample rewards. To promote efficient reasoning, we employ a rank-based reward that favors shorter correct solutions, and update the routing policy via a closed-form KL-regularized policy improvement step distilled into a neural router. This design encourages concise answers on easy problems while reserving longer reasoning for harder ones, achieving improved accuracy-efficiency trade-offs across multiple reasoning benchmarks.
