---
title: "BFS-PO: Best-First Search for Large Reasoning Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.14917"
tags: ["BFS-PO", "推理模型", "过度思考"]
---

# BFS-PO: Best-First Search for Large Reasoning Models

提出BFS-PO，用最佳优先搜索构建推理树并选最短正确链，兼顾准确率与推理长度。

[阅读原文](https://arxiv.org/abs/2602.14917)

## 内容

arXiv:2602.14917v2 Announce Type: replace-cross
Abstract: Large Reasoning Models (LRMs) have shown excellent performance in reasoning tasks using long Chains of Thought (CoTs). However, this has also led to a significant increase of computational costs and the generation of verbose output, a phenomenon known as overthinking. The tendency to overthink is often exacerbated by Reinforcement Learning (RL) algorithms such as GRPO/DAPO. In this paper, we propose BFS-PO, an RL algorithm which alleviates this problem using a Best-First Search exploration strategy. Specifically, the reasoning chains generated at training time by BFS-PO are organized into a search tree, within which the shortest correct sequence is selected as the best and expanded using a backtracking mechanism based on maximum entropy nodes. In this way, we bias the exploration of the solution space towards the search for increasingly shorter solutions, training the LRM to generate progressively more concise answers. Using different benchmarks and base LRMs, we show that BFS-PO can simultaneously increase the LRM accuracy and shorten its reasoning chains.
