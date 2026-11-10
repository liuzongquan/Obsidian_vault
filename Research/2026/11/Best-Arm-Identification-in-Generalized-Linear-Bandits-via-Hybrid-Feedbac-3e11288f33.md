---
title: "Best Arm Identification in Generalized Linear Bandits via Hybrid Feedback"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.05745"
tags: ["GLB", "最优臂识别", "混合反馈"]
---

# Best Arm Identification in Generalized Linear Bandits via Hybrid Feedback

研究混合（绝对奖励与对决）反馈下广义线性bandit的固定置信度最优臂识别，提出置信序列与混合Track-and-Stop算法。

[阅读原文](https://arxiv.org/abs/2605.05745)

## 内容

arXiv:2605.05745v2 Announce Type: replace
Abstract: We study fixed-confidence best arm identification in generalized linear bandits under a hybrid feedback model: at each round, the learner may query either (i) absolute reward feedback from a single arm or (ii) relative (dueling) feedback from an arm pair, both governed by generalized linear models. We introduce a likelihood-ratio--based confidence sequence that unifies heterogeneous generalized linear observations and yields an explicit ellipsoidal confidence set under a self-concordance assumption. Building on this confidence set, we propose a hybrid Track-and-Stop algorithm that adaptively allocates queries by tracking a minimax-optimal design over a joint action space of arms and pairs. We establish $\delta$-correctness and provide almost-sure asymptotic upper bounds on the stopping time. We further extend the framework to a cost-aware setting that accounts for heterogeneous acquisition costs across feedback modalities. Empirical experiments demonstrate that the proposed algorithms significantly improve sample efficiency over baseline methods.
