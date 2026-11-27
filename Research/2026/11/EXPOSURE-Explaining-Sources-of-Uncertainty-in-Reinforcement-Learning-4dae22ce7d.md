---
title: "EXPOSURE: Explaining Sources of Uncertainty in Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34248"
tags: ["EXPOSURE", "Shapley值", "不确定性"]
---

# EXPOSURE: Explaining Sources of Uncertainty in Reinforcement Learning

论文提出EXPOSURE，用掩码感知信念网络同时做动作选择与Shapley解释，分解回报方差与信念熵。

[阅读原文](https://arxiv.org/abs/2611.34248)

## 内容

arXiv:2611.34248v1 Announce Type: new
Abstract: Shapley values in reinforcement learning are used to explain which observation features drive an agent's behavior and expected return, but not its certainty. Explaining certainty requires understanding how observation features influence different sources of return uncertainty, and Shapley values need the agent's prediction for every subset of visible features. We propose EXPOSURE, which uses one mask-aware belief network for both action selection and Shapley explanations. It explains the variance of the return, split into an observational part due to missing features and an inherent part due to the environment's own randomness, and the entropy of its belief over the masked features. In tic-tac-toe and Minesweeper, where exact Shapley values are computable, EXPOSURE gives more accurate explanations of expected return and its uncertainty, while uniquely explaining belief uncertainty.
