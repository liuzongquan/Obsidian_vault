---
title: "Learning Shortest Paths with Generative Flow Networks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.01786"
tags: ["GFlowNets", "最短路径", "魔方"]
---

# Learning Shortest Paths with Generative Flow Networks

证明总流量最小时GFlowNets前向/后向策略沿最短路径遍历，提出流正则化方法用于排列环境和魔方求解。

[阅读原文](https://arxiv.org/abs/2603.01786)

## 内容

arXiv:2603.01786v2 Announce Type: replace-cross
Abstract: In this paper, we present a novel learning framework for finding shortest paths in graphs utilizing Generative Flow Networks (GFlowNets). First, we examine theoretical properties of GFlowNets in non-acyclic environments in relation to shortest paths. We prove that, if the total flow is minimized, forward and backward policies traverse the environment graph exclusively along shortest paths between the initial and terminal states. Building on this result, we reduce shortest-path finding in an arbitrary unweighted graph to finding a non-acyclic GFlowNet with minimal total flow, and approximate it in practice by training with flow regularization. We experimentally demonstrate the performance of our method in pathfinding in permutation environments and in solving Rubik's Cubes of various sizes. For the latter problems, our approach shows competitive results with state-of-the-art machine learning approaches designed specifically for this task in terms of the solution length, while requiring smaller search budget at test-time.
