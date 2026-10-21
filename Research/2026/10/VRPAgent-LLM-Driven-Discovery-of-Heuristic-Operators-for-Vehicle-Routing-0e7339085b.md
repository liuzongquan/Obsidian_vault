---
title: "VRPAgent: LLM-Driven Discovery of Heuristic Operators for Vehicle Routing Problems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2510.07073"
tags: ["VRPAgent", "车辆路径", "启发式算子"]
---

# VRPAgent: LLM-Driven Discovery of Heuristic Operators for Vehicle Routing Problems

提出VRPAgent框架，用LLM生成嵌入统一元启发式的路径问题专用算子并经遗传搜索迭代，在CVRP、VRPTW与PCVRP上超越手工与学习型方法，仅需单核CPU。

[阅读原文](https://arxiv.org/abs/2510.07073)

## 内容

arXiv:2510.07073v2 Announce Type: replace
Abstract: Designing high-performing heuristics for vehicle routing problems (VRPs) is a complex task that requires both intuition and deep domain knowledge. Large language model (LLM)-based code generation has recently shown promise across many domains, but it still falls short of producing heuristics that rival those crafted by human experts. In this paper, we propose VRPAgent, a framework for VRPs that integrates LLM-generated components into a metaheuristic and refines them through a novel genetic search. By using the LLM to generate problem-specific operators, embedded within a shared metaheuristic framework for VRPs, VRPAgent keeps tasks manageable, guarantees correctness, and still enables the discovery of novel and powerful strategies. Across multiple VRPs, including the capacitated VRP, the VRP with time windows, and the prize-collecting VRP, our method discovers heuristic operators that outperform handcrafted methods and recent learning-based approaches while requiring only a single CPU core. To our knowledge, VRPAgent is one of the first LLM-based methods to advance the state-of-the-art in VRPs, highlighting a promising future for automated heuristics discovery.
