---
title: "When More Objectives Make Identification Easier: The Role of Preferences and Feedback"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18577"
tags: ["多目标bandit", "最优臂识别", "偏好顺序"]
---

# When More Objectives Make Identification Easier: The Role of Preferences and Feedback

研究多目标bandit中的最优臂识别，证明识别更大最优集可能比识别唯一最优更省样本，并提出匹配下界的OATS算法。

[阅读原文](https://arxiv.org/abs/2610.18577)

## 内容

arXiv:2610.18577v1 Announce Type: cross
Abstract: Best-arm identification (BAI) aims to identify the optimal arm using as few samples as possible. While most existing work focuses on a single objective, many real-world applications involve multiple criteria, which motivates the study of BAI in multi-objective bandits. Intuitively, multi-objective identification seems harder, since the learner must identify optimal arms in a higher-dimensional reward space; however, the additional objectives also provide richer feedback that can reduce the required exploration. In this paper, we characterize when and why multiple objectives can make BAI easier. For Gaussian bandits, we establish a characteristic-time lower bound for fixed-confidence identification that holds uniformly across preference orders. Through explicit comparisons under Pareto, linear, and lexicographic preferences, we reveal three phenomena: (i) identifying a larger optimal set can require fewer samples than identifying a unique optimum; (ii) the advantage of vector feedback over coordinate feedback depends fundamentally on the preference order; and (iii) multi-objective identification can require fewer samples than even the easiest corresponding single-objective problem. Finally, we propose Order-Aware Track-and-Stop (OATS), an algorithm that is correct at any prescribed confidence level and asymptotically matches the lower bound.
