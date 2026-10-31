---
title: "Leveraging Recourse and Size Bounds for OnlineKnapsack with Removable Items"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 62
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.40290"
tags: ["在线背包", "竞争比", "recourse"]
---

# Leveraging Recourse and Size Bounds for OnlineKnapsack with Removable Items

研究可移除物品的在线无权重背包问题，结合物品尺寸上界知识与recourse给出竞争比的紧界与自适应算法。

[阅读原文](https://arxiv.org/abs/2610.40290)

## 内容

arXiv:2610.40290v1 Announce Type: cross
Abstract: In the online unweighted knapsack problem, items arrive sequentially and must be accepted or rejected immediately for a bounded-capacity knapsack, aiming to maximize the total size of accepted items. When decisions are irrevocable, no algorithm achieves a non-trivial competitive ratio. An essential relaxation that circumvents this impossibility is to allow previously accepted items to be removed from the knapsack (a.k.a. removal). In this work, we investigate possible further improvements on the competitive ratio with removal by bringing together two other previously proposed model extensions: knowledge of an upper bound on the item sizes (a.k.a. bound awareness) and ability to reinsert previously rejected items(a.k.a.recourse). Our contributions are twofold. First, we establish close upper and lower bounds on the competitive ratio under bound awareness, removal and recourse. We show that significant improvements on the best known competitive ratio are possible when the upper bound on the item sizes is not too restrictive and only few uses of recourse are available. Second, we introduce the notion of adaptive online algorithms which do not require to know any upper bound on the item sizes but still achieve performance guarantees comparable to the ones obtained under the bound awareness model.
