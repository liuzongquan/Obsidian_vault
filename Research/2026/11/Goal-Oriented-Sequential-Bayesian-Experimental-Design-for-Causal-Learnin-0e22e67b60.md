---
title: "Goal-Oriented Sequential Bayesian Experimental Design for Causal Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2507.07359"
tags: ["GO-CBED", "因果实验设计", "贝叶斯"]
---

# Goal-Oriented Sequential Bayesian Experimental Design for Causal Learning

提出GO-CBED目标导向贝叶斯实验设计，直接最大化用户指定因果量的期望信息增益。

[阅读原文](https://arxiv.org/abs/2507.07359)

## 内容

arXiv:2507.07359v2 Announce Type: replace-cross
Abstract: We present GO-CBED, a goal-oriented Bayesian framework for sequential causal experimental design. Unlike conventional approaches that select interventions aimed at inferring the full causal model, GO-CBED directly maximizes the expected information gain (EIG) on user-specified causal quantities of interest, enabling more targeted and efficient experimentation. The framework is both non-myopic, optimizing over entire intervention sequences, and goal-oriented, targeting only model aspects relevant to the causal query. To address the intractability of exact EIG computation, we introduce a variational lower bound estimator, optimized jointly through a transformer-based policy network and normalizing flow-based variational posteriors. The resulting policy enables real-time decision-making via an amortized network. We demonstrate that GO-CBED consistently outperforms existing baselines across various causal reasoning and discovery tasks-including synthetic structural causal models and semi-synthetic gene regulatory networks-particularly in settings with limited experimental budgets and complex causal mechanisms. Our results highlight the benefits of aligning experimental design objectives with specific research goals and of forward-looking sequential planning.
