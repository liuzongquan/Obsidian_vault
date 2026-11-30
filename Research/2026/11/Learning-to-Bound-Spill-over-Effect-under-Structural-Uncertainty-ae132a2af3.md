---
title: "Learning to Bound Spill-over Effect under Structural Uncertainty"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36749"
tags: ["溢出效应", "因果推断", "图结构"]
---

# Learning to Bound Spill-over Effect under Structural Uncertainty

在图结构不确定下提出学习式溢出效应上下界，用结构提议网络生成可行自图并约束次双层的对抗学习求解，仿真数据验证有效。

[阅读原文](https://arxiv.org/abs/2611.36749)

## 内容

arXiv:2611.36749v1 Announce Type: new
Abstract: Causal inference on graphs has attracted increasing attention due to possible interactions among units. One main challenge is the spill-over effects, i.e., the influence of treatments on neighboring nodes on the target outcome. However, the observed graphs may suffer from inconsistency between local network structure and the interference mechanism, which invalidates the identifiability guarantee of existing spill-over estimators. To address the challenge, we propose learning to bound spill-over effects under local structural uncertainty, which aims to obtain optimization-based bounds for uncertain nodes over a learned feasible set of probably consistent ego-graphs. Specifically, we start by introducing a structure proposal network that maps the ego-graph of uncertain nodes to probably consistent candidate graphs, where a spill-over effect estimator is introduced to explore the upper and lower limits of the spill-over effect by traversing the feasible ego-graph space defined by the generator. The generated ego-graphs are constrained to preserve the incomplete information (closeness) and be indistinguishable from the consistent ego-graphs sampled from stable nodes (consistency), whereas the spill-over estimator is constrained to be compatible with the observed outcomes on the network (faithfulness). We formulate the above objectives as a constrained, bi-level adversarial learning framework, where an efficient and stable EM-based objective is proposed to solve the optimization problem. Experiments on both simulated and semi-simulated datasets show the effectiveness of the proposed method.
