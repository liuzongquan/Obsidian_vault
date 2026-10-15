---
title: "Not All Criteria Matter: Importance-Aware Criteria Weighting for Rubric-Based LLM Evaluation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19915"
tags: ["ICW", "评分标准加权", "成对比较"]
---

# Not All Criteria Matter: Importance-Aware Criteria Weighting for Rubric-Based LLM Evaluation

提出重要性感知评分标准加权ICW，用LLM成对比较导出权重并修正不一致，优于均匀加权并改善下游RL策略模型。

[阅读原文](https://arxiv.org/abs/2610.19915)

## 内容

arXiv:2610.19915v1 Announce Type: new
Abstract: Rubric-based evaluation assesses the responses of large language models (LLMs) by aggregating the verification results of explicit criteria, yet not all criteria matter equally. However, existing methods commonly aggregate the verification results with uniform weighting, which assigns minor and overlapping criteria the same weight as essential ones and thus produces misleading evaluation scores. Although some methods prompt an LLM to directly assign weights, direct weighting requires a holistic judgment over all criteria that LLMs struggle to make reliably. To address these limitations, we propose Importance-Aware Criteria Weighting (ICW), which derives the weights of criteria from pairwise importance comparisons made by an LLM. Specifically, ICW transforms the holistic judgment over all criteria into a series of pairwise importance comparisons, checks and revises inconsistent comparisons, and derives the weights from the principal eigenvector of the comparison matrix. Extensive experiments demonstrate that ICW consistently outperforms uniform weighting and competitive weighting methods, and translates into better policy models in downstream reinforcement learning.
