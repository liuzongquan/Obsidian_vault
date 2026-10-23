---
title: "DGA$_2$D: Directed Graph-Guided Automated Algorithm Design with Large Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.00700"
tags: ["DGA2D", "启发式设计", "组合优化"]
---

# DGA$_2$D: Directed Graph-Guided Automated Algorithm Design with Large Language Models

提出有向图引导的自动算法设计框架DGA2D，将程序空间建模为算子节点图并做一阶路径相关信用分配，12类组合优化问题上平均归一化差距最多降10.96个百分点。

[阅读原文](https://arxiv.org/abs/2608.00700)

## 内容

arXiv:2608.00700v2 Announce Type: replace
Abstract: The rapid development of Large Language Models (LLMs) has opened new avenues for Automated Heuristic Design (AHD) for solving NP-hard combinatorial optimization problems (COPs). However, existing LLM-driven AHD methods are largely confined to rigid solver templates, relegating the search process to isolated module tuning. Transitioning to fully autonomous, system-level algorithm design is essential but fraught with low reliability of generated operators, extremely large search spaces, and ineffective credit assignment. To overcome these drawbacks, this paper proposes a Directed Graph-Guided Automated Algorithm Design framework, termed DGA$\_2$D. It structures the open-ended program space as a directed graph, where each node represents a functional operator that can be instantiated using one of multiple candidate code implementations, while directed walks constitute complete algorithmic pipelines. A first-order path-dependent credit assignment mechanism is introduced to evaluate code variations strictly based on their topological context. Extensive experiments across 12 distinct COPs, ranging from complex scheduling to routing, demonstrate the consistent empirical advantages of DGA$\_2$D. It reduces the average normalized gap by up to 10.96 percentage points compared to state-of-the-art LLM baselines.
