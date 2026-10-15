---
title: "Boosting the Learning for Ranking Patterns"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.16511"
tags: ["模式排序", "AHP", "主动学习"]
---

# Boosting the Learning for Ranking Patterns

提出将模式排序函数学习建模为多准则决策，使用AHP与主动学习减少用户查询并保持排序质量。

[阅读原文](https://arxiv.org/abs/2610.16511)

## 内容

arXiv:2610.16511v1 Announce Type: new
Abstract: Pattern mining is a valuable tool for exploratory data analysis, but identifying relevant patterns for a specific user is challenging. Various interestingness mea- sures have been developed to evaluate patterns, but they may not efficiently estimate user-specific functions. Learning user-specific functions by ranking patterns has been proposed, but this requires significant time and training samples. In this paper, we present a solution that formulates the problem of learning pattern ranking functions as a multicriteria decision making problem. Our approach uses Analytic Hierarchy Process (AHP) to elicit weights for different interestingness measures based on user preference. We also propose an active learning mode with a sensitivity-based heuristic to minimize user ranking queries while still providing high-quality results. Experiments show that our approach significantly reduces running time and returns precise pattern ranking while being robust to user error, compared to state-of-the-art approaches.
