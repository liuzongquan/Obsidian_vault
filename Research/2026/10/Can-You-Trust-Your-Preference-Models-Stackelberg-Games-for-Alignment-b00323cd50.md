---
title: "Can You Trust Your Preference Models? Stackelberg Games for Alignment"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.15008"
tags: ["Stackelberg", "偏好模型", "对齐"]
---

# Can You Trust Your Preference Models? Stackelberg Games for Alignment

将偏好模型对抗搜索建模为Stackelberg博弈，用集成分歧寻找可翻转比较，SMIDA算法提升对齐鲁棒性。

[阅读原文](https://arxiv.org/abs/2610.15008)

## 内容

arXiv:2610.15008v1 Announce Type: new
Abstract: Language models are frequently aligned to human preferences via imperfect evaluators whose errors can be exploited during optimization. We train policies to search for comparisons on which an evaluator may reverse the underlying preference, providing candidates for additional supervision. Since human preferences are unavailable during policy training, we use disagreement among an ensemble of preference models as a proxy for prediction error. We formulate this search as a zero-sum Stackelberg game between two opposing policies, a Leader which tries to minimize disagreement, and a Follower which maximizes it. For a general class of finite contextual Stackelberg games, we establish equilibrium existence and, under regularization, uniqueness and a closed-form characterization. We introduce Stackelberg Mirror Descent-Ascent (SMIDA), a two-timescale algorithm with linear last-iterate convergence in the tabular setting, and develop a neural policy-gradient analogue. Experiments with a synthetic oracle support disagreement as an informative proxy for prediction error. On held out data the trained policies outperform reference policies and increase the fraction of comparisons that exceed a disagreement threshold and reverse the oracle's preference.
