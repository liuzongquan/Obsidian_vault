---
title: "Similarity-Constrained Reweighting for Complex Query Answering on Knowledge Graphs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29596"
tags: ["知识图谱", "复杂查询问答", "相似性约束"]
---

# Similarity-Constrained Reweighting for Complex Query Answering on Knowledge Graphs

论文提出SCORE方法在知识图谱复杂查询的任意变量上引入相似性约束，仅需在验证集上调两个超参。

[阅读原文](https://arxiv.org/abs/2611.29596)

## 内容

arXiv:2611.29596v1 Announce Type: new
Abstract: Machine learning models for Complex Query Answering (CQA) on knowledge graphs estimate the likelihood of answers that are not reachable via direct traversal. Recent work has proposed extending such queries with soft entity constraints, which require the target variable to be similar or dissimilar to specified sets of entities. We study a more general formulation where similarity constraints are specified on an arbitrary variable in a query, and introduce SCORE: a computationally efficient and interpretable method for incorporating similarity constraints on an arbitrary variable of a query. SCORE is based on a lightweight and interpretable score adjustment function that only requires tuning two hyperparameters on a validation set. Our experiments show that SCORE effectively incorporates preferences while maintaining strong query answering performance. It significantly improves ranking quality when constraints apply to the target variable and performs effectively in the more general case involving constraints on intermediate variables, and its performance remains robust when applied to several existing methods for CQA. Our implementation is available at https://github.com/dfdazac/score.
