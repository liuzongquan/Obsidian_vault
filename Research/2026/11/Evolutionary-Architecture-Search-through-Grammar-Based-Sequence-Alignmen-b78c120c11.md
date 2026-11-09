---
title: "Evolutionary Architecture Search through Grammar-Based Sequence Alignment"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2512.04992"
tags: ["架构搜索", "序列对齐", "进化搜索"]
---

# Evolutionary Architecture Search through Grammar-Based Sequence Alignment

将Smith-Waterman局部对齐引入语法进化架构搜索计算编辑距离，支持交叉算子并大幅降低计算复杂度。

[阅读原文](https://arxiv.org/abs/2512.04992)

## 内容

arXiv:2512.04992v2 Announce Type: replace-cross
Abstract: Neural architecture search (NAS) in expressive search spaces is a computationally hard problem, but it also holds the potential to automatically discover completely novel and performant architectures. To achieve this we need effective search algorithms that can identify powerful components and reuse them in new candidate architectures. In this paper, we introduce two adapted variants of the Smith-Waterman algorithm for local sequence alignment and use them to compute the edit distance in a grammar-based evolutionary architecture search. These algorithms enable us to efficiently calculate a distance metric for neural architectures and to generate a set of hybrid offspring from two parent models. This facilitates the deployment of crossover-based search heuristics, allows us to perform a thorough analysis on the architectural loss landscape, and track population diversity during search. We highlight how our method vastly improves computational complexity over previous work and enables us to efficiently compute shortest paths between architectures. When instantiating the crossover in evolutionary searches, we achieve competitive results, outperforming competing methods. Future work can build upon this new tool, discovering novel components that can be used more broadly across neural architecture design, and broadening its applications beyond NAS.
