---
title: "The Pok\\'emon Theorem: Fairness Criteria Can't Catch 'Em All"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.09221"
tags: ["算法公平", "不可能定理", "Pareto前沿"]
---

# The Pok\'emon Theorem: Fairness Criteria Can't Catch 'Em All

证明任何有限公平性清单都无法保证公平，并给出近似公平特征与预测信号的Pareto前沿。

[阅读原文](https://arxiv.org/abs/2605.09221)

## 内容

arXiv:2605.09221v2 Announce Type: replace-cross
Abstract: Debates around algorithmic fairness rarely end. Models considered "fair" by one criterion are soon shown to be unfair by another. We prove that this is unavoidable. Satisfying any finite checklist of fairness criteria never certifies fairness itself, since the model may always violate yet another criterion. We call this the Pok\'emon theorem: you can't catch them all. In fact, trying to catch all criteria recovers the classical impossibility theorems. Since these violations come from differences between the groups' data, a natural remedy would be to make the data fair by learning fair features. Unfortunately, this, too, is impossible: features that scrub out sensitive group information also scrub out all predictive signal. While exact fairness is out of reach, approximate fairness is not. We derive the Pareto frontier between fairness and predictive signal for approximately fair features, and show how to attain it.
