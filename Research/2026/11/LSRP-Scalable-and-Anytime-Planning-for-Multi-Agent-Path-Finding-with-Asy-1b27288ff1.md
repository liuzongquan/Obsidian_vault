---
title: "LSRP*: Scalable and Anytime Planning for Multi-Agent Path Finding with Asynchronous Actions"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 66
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10363"
tags: ["LSRP*", "多智能体路径规划", "异步动作"]
---

# LSRP*: Scalable and Anytime Planning for Multi-Agent Path Finding with Asynchronous Actions

提出支持异步动作的随时规划器LSRP*，可处理比LSRP多25%的智能体并降低最多40%解成本。

[阅读原文](https://arxiv.org/abs/2611.10363)

## 内容

arXiv:2611.10363v1 Announce Type: cross
Abstract: Multi-Agent Path Finding (MAPF) seeks collision-free paths for multiple agents from their respective starting locations to their respective goal locations while minimizing path costs. Although many MAPF algorithms were developed, most of them rely on a common assumption on synchronized actions, where the actions of all agents start at the same time and always take a time unit. This assumption may limit the use of MAPF planners in practice. To get rid of this assumption, recently, an algorithm called Loosely Synchronized Rule-based Planning (LSRP) was proposed, which can find sub-optimal solutions for many agents. However, LSRP often finds poor quality solutions due to its unbounded sub-optimality. This paper develops a new anytime planner called LSRP\* that can keep improving solution quality after the initial solution is obtained until the runtime budget depletes. We analyze the properties of LSRP\* and test it against several baselines with up to 1000 agents on various maps. LSRP\* can handle up to 25% more agents than LSRP and can reduce up to 40% of the solution cost found by LSRP.
