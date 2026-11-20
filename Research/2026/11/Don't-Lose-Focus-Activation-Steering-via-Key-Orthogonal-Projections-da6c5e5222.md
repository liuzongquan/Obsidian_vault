---
title: "Don't Lose Focus: Activation Steering via Key-Orthogonal Projections"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.06342"
tags: ["SKOP", "激活引导", "注意力重路由"]
---

# Don't Lose Focus: Activation Steering via Key-Orthogonal Projections

提出保持关键token注意力的正交投影引导方法，在保留95%以上引导效果的同时将效用损失降低5-7倍。

[阅读原文](https://arxiv.org/abs/2605.06342)

## 内容

arXiv:2605.06342v2 Announce Type: replace
Abstract: Activation steering controls LLM behaviour towards target behaviour by intervening in internal representations, yet it often degrades reasoning and retrieval performance. We argue that a primary cause of this trade-off is attention rerouting: steering vectors alter query-key matching, shifting attention away from contextually important tokens toward less informative ones. To address this, we propose Steering via Key-Orthogonal Projections (SKOP), a steering method that constrains harmful attention rerouting without eliminating steering efficacy. SKOP achieves this by preserving attention patterns on a small set of focus tokens the model relies on for reasoning and retrieval, while allowing redistribution among less critical tail tokens. Across multiple steering benchmarks, we show that SKOP achieves the best joint steering-utility trade-off, reducing utility degradation by 5-7x while retaining over 95% of vanilla steering efficacy. Our results further suggest that, in long-context retrieval settings where vanilla steering approaches are ineffective, SKOP can maintain robust performance by avoiding attention rerouting.
