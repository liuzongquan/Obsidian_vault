---
title: "Predicting Task Difficulty Without Rollouts"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.05797"
tags: ["任务难度预测", "智能体基准", "token熵"]
---

# Predicting Task Difficulty Without Rollouts

跨17个智能体基准研究无rollout的任务难度预测，指出AUC可能掩盖估计误差，token级熵是有用信号，残差可暴露环境缺陷。

[阅读原文](https://arxiv.org/abs/2608.05797)

## 内容

arXiv:2608.05797v3 Announce Type: replace-cross
Abstract: A fundamental challenge in evaluating and training autonomous agents is measuring the intrinsic difficulty of the tasks they attempt. Estimating this quantity can be useful for environment designers creating synthetic data or benchmarks, as well as for constructing training curricula, thereby offering a way to reduce compute costs. Such an estimation becomes increasingly important as agents (particularly LLM-based) move into longer-horizon domains, where empirical trial-and-error becomes a severe computational bottleneck. However existing work is largely confined to static tasks and relies on evaluation metrics that, as we show, can give an incomplete picture of predictive performance. In this paper we study ex ante difficulty prediction across 17 agentic benchmarks spanning coding, mathematics, machine learning, web navigation, function calling, and other domains. We find that AUC can mask poor difficulty estimates, identify token-level entropy as a useful predictive signal, and demonstrate how residuals between expected and observed difficulty can expose environment flaws such as contamination and infeasibility.
