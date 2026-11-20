---
title: "CRAFT: Constrained Route planning with Adaptive Framework and Template-based code generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25128"
tags: ["CRAFT", "路径规划", "代码生成"]
---

# CRAFT: Constrained Route planning with Adaptive Framework and Template-based code generation

提出CRAFT框架，让LLM解析自然语言约束路径查询并生成搜索函数，在加州路网2600条查询上评估。

[阅读原文](https://arxiv.org/abs/2611.25128)

## 内容

arXiv:2611.25128v1 Announce Type: cross
Abstract: Everyday routing requests are rarely a point-to-point shortest path. A driver may need to visit stops, sometimes in a fixed order, under time budgets or distance limits, and perhaps recharge their EV car along the way. Each combination is a distinct routing problem that classically requires its own algorithm, so no fixed solver covers the space of queries users may ask. This paper presents CRAFT, which takes a constrained routing query as free text and returns a route that satisfies the user's requirements on a real road network. An LLM parses the query and generates four search functions, which a generic graph-search engine executes on the road network. We formalize the underlying problem as State-Expanded RCSP (SE-RCSP), which extends resource-constrained shortest paths (RCSP) with non-additive state such as node-dependent resets and discrete progress tracking. We evaluate CRAFT on 2,600 natural-language queries over California road networks against two baselines, analyzing correctness, constraint violations, long-distance scalability, and semantic POI filtering.
