---
title: "EXPOSURE: Explaining Sources of Uncertainty in Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34248"
tags: ["EXPOSURE", "Shapley值", "不确定性解释"]
---

# EXPOSURE: Explaining Sources of Uncertainty in Reinforcement Learning

提出单一掩码感知信念网络同时做动作选择与Shapley解释，可将回报方差拆为观测部分与环境固有部分，并解释信念熵。

[阅读原文](https://arxiv.org/abs/2611.34248)

## 内容

arXiv:2611.34248v1 Announce Type: new
Abstract: Shapley values in reinforcement learning are used to explain which observation features drive an agent's behavior and expected return, but not its certainty. Explaining certainty requires understanding how observation features influence different sources of return uncertainty, and Shapley values need the agent's prediction for every subset of visible features. We propose EXPOSURE, which uses one mask-aware belief network for both action selection and Shapley explanations. It explains the variance of the return, split into an observational part due to missing features and an inherent part due to the environment's own randomness, and the entropy of its belief over the masked features. In tic-tac-toe and Minesweeper, where exact Shapley values are computable, EXPOSURE gives more accurate explanations of expected return and its uncertainty, while uniquely explaining belief uncertainty.
