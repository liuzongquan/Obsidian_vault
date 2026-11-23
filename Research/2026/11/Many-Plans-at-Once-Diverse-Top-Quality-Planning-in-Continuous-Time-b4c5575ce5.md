---
title: "Many Plans at Once: Diverse Top-Quality Planning in Continuous Time"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27012"
tags: ["MPAO", "轨迹规划", "连续时间"]
---

# Many Plans at Once: Diverse Top-Quality Planning in Continuous Time

论文提出MPAO在连续时间规划中同时追求低代价与多样性，在四个域40个实例中全部求解，接触丰富操作上返回更多优质方案。

[阅读原文](https://arxiv.org/abs/2611.27012)

## 内容

arXiv:2611.27012v1 Announce Type: new
Abstract: Planners for physical systems usually return a single trajectory, which leaves no alternative when an unmodeled constraint invalidates the chosen route or downstream preferences change. A set of plans computed in advance provides ready-made alternatives and warm-starts for fast adaptation, but only if the plans are both low-cost and mutually distinct. Discrete planning addresses this with top-quality and diverse planning, but these ideas do not transfer to continuous time, where every valid trajectory has infinitely many valid near-copies, and existing trajectory planners converge to one or a few solutions. We present Many Plans at Once (MPAO), which treats every plan it finds as a reason to search elsewhere: it samples untrained neural networks whose outputs meet the boundary conditions by construction, trains corrections shared by networks from the same distribution, stores every validated plan, and adapts its sampling to what it has found, which makes it anytime. We define the goal by bringing the cost bound of top-quality planning and the distinctness threshold of diverse planning to continuous time. Under equal budgets against five baselines, MPAO is the only method that solves all 40 instances across four domains. On contact-rich manipulation, it is the only method with plans within 25% of the best known cost on one task, and returns about ten times as many such plans as the strongest baseline on the other two.
