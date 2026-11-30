---
title: "Subspace-Focused Search for Optimal Coalition Structure Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37408"
tags: ["联盟结构生成", "动态规划", "多智能体"]
---

# Subspace-Focused Search for Optimal Coalition Structure Generation

给出首个基于参数配置的最优联盟结构生成算法，用动态规划加分支限界聚焦解子空间，并通过预处理自动调参，多种收益分布下优于现有方法。

[阅读原文](https://arxiv.org/abs/2611.37408)

## 内容

arXiv:2611.37408v1 Announce Type: new
Abstract: Coalition formation is a central approach for multi-agent coordination, which has been an active research topic in AI over the past three decades. It involves partitioning agents into coalitions to maximize the system's performance. In this paper, we provide the first algorithm based on parameter configuration for optimal coalition structure generation. We analyze how parts of the solution space can be searched using a set of parameters with guarantees of fully searching them. We introduce a new algorithm that searches the entire solution space using dynamic programming with a branch-and-bound technique both focused on solution subspaces. We devise a preprocessing phase that automatically tunes all of the parameters of the algorithm. This involves analyzing the results of combining sets of parameters on the entire solution space to come up with the best set of parameters. A bit more formally, ``the best set of parameters'' here means the best sets of coalitions to consider to search the entire solution space with the shortest run time. With experiments over several common value distributions, we show that the high-performing parameters selected by the preprocessing phase enable our algorithm to rapidly search the solution subspaces and outperform current state-of-the-art for several value distributions.
