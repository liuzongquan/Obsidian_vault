---
title: "LLM Genetic Feature Engineering"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31277"
tags: ["遗传算法", "特征工程", "特征重要性"]
---

# LLM Genetic Feature Engineering

提出在单个特征层面做选择、交叉与变异的遗传算法进行LLM特征工程，可融合个体与组级特征指标，提升预测性能与可解释性。

[阅读原文](https://arxiv.org/abs/2611.31277)

## 内容

arXiv:2611.31277v1 Announce Type: cross
Abstract: Feature Engineering is the (traditionally manual) process of constructing derived variables from an existing dataset by combining, transforming, or otherwise manipulating the original data fields to reduce statistical noise and extract meaningful, domain-specific quantities of interest from the raw dataset. Recent work demonstrates promising progress toward the au tomation of this process through the integration of large language models (LLMs) and various metaheuristics to guide the search for useful features. We build on this approach by introducing a novel genetic algorithm that implements selection, crossover, and mutation at the individual feature level, rather than at the level of the entire engineered feature set. In doing so, we enable in-process statistical analysis of newly-generated features, thereby enabling the genetic algorithm to simultaneously integrate individual and group-level feature metrics into its selec tion process. We demonstrate this capability using state-of-the-art feature importance metrics, and show that this approach yields superior predictive performance while driving meaningful improvements in feature relevance, algorithm robustness, and overall model interpretability.
