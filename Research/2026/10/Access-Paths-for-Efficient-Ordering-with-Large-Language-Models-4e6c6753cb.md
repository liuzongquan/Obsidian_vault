---
title: "Access Paths for Efficient Ordering with Large Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2509.00303"
tags: ["LLM ORDER BY", "语义排序", "预算优化器"]
---

# Access Paths for Efficient Ordering with Large Language Models

研究LLM语义排序算子的多种物理实现，提出预算感知优化器动态选择近最优访问路径。

[阅读原文](https://arxiv.org/abs/2509.00303)

## 内容

arXiv:2509.00303v5 Announce Type: replace-cross
Abstract: In this work, we present the \texttt{LLM ORDER BY} semantic operator as a logical abstraction and conduct a systematic study of its physical implementations. First, we propose several improvements to existing semantic sorting algorithms and introduce a semantic-aware external merge sort algorithm. Our extensive evaluation reveals that no single implementation offers universal optimality on all datasets. From our evaluations, we observe a general scaling relationship between sorting cost and the ordering quality for comparison-based algorithms. Building on these insights, we design a budget-aware optimizer that utilizes heuristic rules, LLM-as-Judge evaluation, and consensus aggregation to dynamically select the near-optimal access path for LLM ORDER BY. In our extensive evaluations, our optimizer consistently achieves ranking accuracy on par with or superior to the best static methods across all benchmarks. We believe that this work provides foundational insights into the principled optimization of semantic operators essential for building robust, large-scale LLM-powered analytic systems.
