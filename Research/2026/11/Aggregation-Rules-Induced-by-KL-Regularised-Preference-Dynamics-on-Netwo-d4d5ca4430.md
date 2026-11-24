---
title: "Aggregation Rules Induced by KL-Regularised Preference Dynamics on Networks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30941"
tags: ["偏好动力学", "KL正则", "聚合规则"]
---

# Aggregation Rules Induced by KL-Regularised Preference Dynamics on Networks

分析网络中智能体各自用KL正则偏好动态对齐模型时的聚合规则，区分集体、基数与序数结果。

[阅读原文](https://arxiv.org/abs/2611.30941)

## 内容

arXiv:2611.30941v1 Announce Type: new
Abstract: We study agents that each align a model to their own preference data while observing one another, and ask which aggregation rule the resulting policies implement. Each round, an agent takes one KL-regularised step. The step involves a reference that the agent is penalised for leaving and a challenger against which its responses are compared, and each of the two may be the agent's own or an average over the agents it observes; attention need not be reciprocal. Aggregating the reference makes the rule collective. Agent $v$ then has the weight $\pi\_v/\beta\_v$, its share of the network's long-run attention divided by its temperature. If, in addition, the challenger is fixed, the agents concentrate on the response maximising $\sum\_v(\pi\_v/\beta\_v)r\_v(y)$, where $r\_v$ is agent $v$'s reward, and the rule is cardinal. If the reference is fixed and the challenger aggregated, the agents' policies at a fixed point generally differ, and any weighted mean of them is an approximate maximal lottery whatever the weights, so the dynamics select no weighting. If both are aggregated, the rule is ordinal: averaged over rounds, the collective policy is a maximal lottery of the influence-weighted preference kernel, up to a slack that we bound. Where a collective rule exists, its weights depend only on the attention weights and the temperatures.
