---
title: "Prediction Is All MoE Needs: Expert Load Distribution Goes from Fluctuating to Stabilizing"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2404.16914"
tags: ["专家负载预测", "MoE训练", "负载均衡"]
---

# Prediction Is All MoE Needs: Expert Load Distribution Goes from Fluctuating to Stabilizing

分析MoE训练中专家负载波动与稳定态，用预测算法实现专家负载预测，GPT3-350M下误差约1.3%。

[阅读原文](https://arxiv.org/abs/2404.16914)

## 内容

arXiv:2404.16914v2 Announce Type: replace-cross
Abstract: MoE facilitates the development of large models by making the computational complexity of the model no longer scale linearly with increasing parameters. The learning sparse gating network selects a set of experts for each token to be processed; however, this may lead to differences in the number of tokens processed by each expert over several successive iterations, i.e., the expert load fluctuations, which reduces computational parallelization and resource utilization. To this end, we traced and analyzed loads of each expert in the training iterations for several large language models in this work, and defined the transient state with "obvious load fluctuation" and the stable state with "temporal locality". Moreover, given the characteristics of these two states and the computational overhead, we deployed three classical prediction algorithms that achieve accurate expert load prediction results. For the GPT3 350M model, the average error rates for predicting the expert load proportion over the next 1,000 and 2,000 steps are approximately 1.3% and 1.8%, respectively. This work can provide valuable guidance for expert placement or resource allocation for MoE model training. Based on this work, we will propose an expert placement scheme for transient and stable states in our coming work.
