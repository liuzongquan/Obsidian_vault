---
title: "Revisiting Learning to Delegate: LLM Discovered Heuristics for Large-Scale Vehicle Routing"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31090"
tags: ["CVRP", "LLM启发式", "子问题选择"]
---

# Revisiting Learning to Delegate: LLM Discovered Heuristics for Large-Scale Vehicle Routing

提出LLM自动启发式设计框架，为大规模CVRP直接构造子问题，在分布外实例上优于神经网络策略。

[阅读原文](https://arxiv.org/abs/2611.31090)

## 内容

arXiv:2611.31090v1 Announce Type: new
Abstract: Efficient vehicle routing is critical to logistics and transportation, yet solving large-scale capacitated vehicle routing problems (CVRP) remains computationally challenging due to their combinatorial complexity. One approach to solve large-scale vehicle routing optimization is to identify promising subproblems and then optimize them using solvers. In this paper, we propose a framework of automatic heuristic design (AHD) in which a large language model (LLM) autonomously refines heuristics for selecting subproblems, enabling effective optimization of large-scale CVRP instances. Compared to prior approaches that train task-specific neural networks to select among heuristically constructed subproblems, our method discovers generalizable, interpretable LLM-generated heuristics to directly construct subproblems. Experiments show that our approach achieves comparable in-distribution performance while outperforming neural network-based policies on out-of-distribution instances with large-scale problems.
