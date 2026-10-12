---
title: "Constructing Pareto Frontiers of Optimal Reasoning Termination Methods for Overthinking in Reasoning Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.13570"
tags: ["过思考", "步进截断", "Pareto前沿"]
---

# Constructing Pareto Frontiers of Optimal Reasoning Termination Methods for Overthinking in Reasoning Models

提出步进截断探测STP刻画推理模型的过思考程度，定义过思考比例与准确率衰减，并在统一框架下构建各终止策略的token-准确率Pareto前沿及OTBench基准。

[阅读原文](https://arxiv.org/abs/2610.13570)

## 内容

arXiv:2610.13570v1 Announce Type: new
Abstract: Reasoning models can benefit from test-time scaling, but continued reasoning may become ineffective or harmful, a phenomenon termed overthinking. Evaluations against full thinking compare accuracy and token usage but lack references for overthinking severity and strategies' theoretical mitigation potential. To characterize overthinking at the model-task level, we first introduce Step-wise Truncation Probing (STP), repeatedly generating answers from multiple retained prefixes along each fixed sampled reasoning trajectory. Using each trajectory's earliest measured position attaining maximum empirical accuracy as a reference, we define Overthinking Ratio and Accuracy Degradation as the fraction of thinking tokens generated afterward and the accuracy decrease from this reference to full thinking, respectively. Secondly, we then formulate dynamic routing, fixed budgets, and dynamic early exit within a unified framework to quantify the theoretical mitigation potential of different termination strategies. Based on this unified framework, we use the complete STP measurements to construct a token-accuracy Pareto frontier for each strategy under a common normalized thinking-token budget. We further develop OTBench, a reusable benchmark built from the STP process, which produced 70.5B reasoning tokens and the corresponding probing measurements across six models and four benchmark groups.
