---
title: "Neural Engineering with Weight-Space Programming: Efficient Tabular Predictors Built by LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01168"
tags: ["CoreTab", "权重空间编程", "表格预测"]
---

# Neural Engineering with Weight-Space Programming: Efficient Tabular Predictors Built by LLMs

提出由LLM智能体直接编写稀疏ReLU网络权重的CoreTab，在TabArena 30任务上位于AUC与推理时间帕累托前沿。

[阅读原文](https://arxiv.org/abs/2612.01168)

## 内容

arXiv:2612.01168v1 Announce Type: cross
Abstract: Tabular foundation models (TFMs) are the most accurate tabular predictors, but they pay for this accuracy at every prediction: each query conditions on the training data again, and the data, or a cache derived from them, must ship with the model. Cheaper predictors, such as tree ensembles and distilled networks, give up accuracy, and all of them set their parameters by optimisation. We ask whether a small predictor obtained without optimisation can strike a better balance. We propose CoreTab, a weight space programming (WSP) framework in which a general-purpose large language model (LLM) agent engineers every weight of a sparse ReLU network from the training data, under a contract that forbids fitting. Only this network is deployed; it needs no LLM, no training data and no cache. On 30 binary classification tasks from TabArena, the engineered networks lie on the Pareto front of ROC-AUC and inference time. With a median of 238 nonzero weights, they are level with an EBM, a tuned RealMLP and default CatBoost and slightly behind tuned CatBoost; they predict faster than every tree model on the same CPU and 238x faster than TabPFN-3.5 with a KV cache on a GPU. Trained by gradient descent, the same architecture is worse on 22 of 30 tasks, which supports our hypothesis that what holds small networks back is how their weights are set. Finally, given TabPFN-3.5 as a teacher, an engineered student is as accurate as a distilled MLP while remaining sparser and faster.
