---
title: "Transit-Oriented Land Use Planning Using Deep Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 66
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10281"
tags: ["DRL4TOD", "公交导向开发", "土地利用优化"]
---

# Transit-Oriented Land Use Planning Using Deep Reinforcement Learning

提出DRL4TOD深度强化学习框架优化站点周边用地类型与容积率，上海两站区效果优于规则法与遗传算法。

[阅读原文](https://arxiv.org/abs/2611.10281)

## 内容

arXiv:2611.10281v1 Announce Type: cross
Abstract: Transit-Oriented Development (TOD) is a key strategy for advancing sustainable urban development by promoting high-density, mixed-use land development within walking distance of public transit stations. However, traditional TOD planning often relies on heuristic methods, making it difficult to efficiently identify quantitatively optimized transit-oriented land use patterns. This paper presents DRL4TOD, a deep reinforcement learning framework that automatically optimizes land use types and floor area ratios (FARs) around transit stations in alignment with TOD principles. DRL4TOD incorporates a graph neural network to capture spatial interdependencies among land parcels, road networks, and metro stations, and uses a DRL-based optimization strategy to assign land-use types and FARs to selected parcels. It jointly optimizes multiple objectives, including land use density, land use diversity, and transit capacity utilization, while minimizing reconstruction costs to account for development feasibility. Applied to two real-world station areas in Shanghai, DRL4TOD consistently outperforms rule-based approaches and genetic algorithms, achieving more effective TOD outcomes with lower reconstruction costs. By adjusting objective weights, the framework enables flexible prioritization, such as placing greater emphasis on cost minimization when financial feasibility is a concern. These results demonstrate DRL4TOD's potential as a decision-support tool for generating coordinated land-use and FAR configurations under planner-specified priorities, rather than prescribing a single fixed design. For policymakers, the framework provides parcel-level, constraint-aware alternatives that make trade-offs among competing objectives explicit and support targeted decisions about development intensity and feasibility.
