---
title: "When Data Selection Pays for Itself: Fixed-Budget Value, Evidence, and What to Test Next"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36110"
tags: ["数据选择", "训练预算", "数据复用"]
---

# When Data Selection Pays for Itself: Fixed-Budget Value, Evidence, and What to Test Next

讨论训练预算与选数成本共享时数据选择收益来源与代价支付位置的评估框架及后续应验证的问题。

[阅读原文](https://arxiv.org/abs/2611.36110)

## 内容

arXiv:2611.36110v1 Announce Type: cross
Abstract: Selection already improves the data a model trains on, and the improvements are not one kind of gain. Deduplication and coverage, quality and diversity, and target relevance remove different examples, pay for the decision in different places, and leave different objects to reuse. A retained fraction of the pool does not say which of those gains was bought. Once the cost of choosing the data shares a budget with training, the same budget also changes which data are worth choosing, so subtracting a selector's cost from a subset chosen in advance is only one of the decisions. Deduplication that counts its overhead, compute-constrained comparisons, and selectors that update during training already locate pieces of this map. The practical value of a plan is the performance it attains under a stated total budget and a stated reuse condition: where the gain comes from, where the cost is paid, what can be reused, and which change of model, target, pool, or stage triggers a re-check.
