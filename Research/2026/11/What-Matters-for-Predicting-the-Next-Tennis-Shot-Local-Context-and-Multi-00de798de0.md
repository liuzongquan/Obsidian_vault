---
title: "What Matters for Predicting the Next Tennis Shot? Local Context and Multi-Attribute Modeling"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35059"
tags: ["HITinnes", "网球预测", "交互历史"]
---

# What Matters for Predicting the Next Tennis Shot? Local Context and Multi-Attribute Modeling

提出HITinnes，用局部交互历史与阶段条件建模预测网球下一拍，Macro-NLL降低2.96%。

[阅读原文](https://arxiv.org/abs/2611.35059)

## 内容

arXiv:2611.35059v1 Announce Type: cross
Abstract: Understanding how tennis players select their next shot is fundamental to characterizing their behavior during competitive matches. Each shot emerges from an evolving sequence of interactions, yet predicting a player's response from recorded match events remains challenging: the predictive value of preceding exchanges is not well understood, while shot attributes exhibit dependencies that vary across serving, returning, and rallying. In this work, we investigate how local interaction history informs multi-attribute next-shot prediction and how such dependencies can be modeled probabilistically. Through analysis of contextual information, we find that recent interactions provide substantial predictive value beyond the current playing state, with more benefits concentrated within a short history window. Building on this finding, we propose HITinnes, a history-informed predictor that integrates interaction-aware event representations with phase-dependent conditional modeling. The framework further accommodates incomplete annotations through factor-wise supervision and produces target-level distributions via exact marginal inference. Experiments on professional men's-singles match records demonstrate that HITinnes outperforms statistical, neural, and alternative multi-attribute predictors, reducing Macro-NLL by 2.96% relative to independent prediction heads while improving Macro-F1. Further analyses reveal the contributions of interaction representation, partial-label learning, and probabilistic inference, offering empirical insights into how temporal context and attribute dependencies shape the predictability of tennis shot behavior.
