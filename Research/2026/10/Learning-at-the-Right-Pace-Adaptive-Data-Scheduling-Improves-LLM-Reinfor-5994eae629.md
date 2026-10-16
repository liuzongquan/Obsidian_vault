---
title: "Learning at the Right Pace: Adaptive Data Scheduling Improves LLM Reinforcement Learning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 85
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.22305"
tags: ["ADS", "数据调度", "强化学习"]
---

# Learning at the Right Pace: Adaptive Data Scheduling Improves LLM Reinforcement Learning

提出自适应数据调度ADS，结合语义聚类采样与策略边界样本选择，平均准确率较GRPO提升5.5%。

[阅读原文](https://arxiv.org/abs/2606.22305)

## 内容

arXiv:2606.22305v2 Announce Type: replace
Abstract: Large Language Models (LLMs) achieve remarkable reasoning capabilities through reinforcement learning (RL) post-training. However, existing RL post-training commonly relies on uniform data sampling, which ignores the semantic structure of the training data and the evolving capability of the training policy. To address these limitations, we propose Adaptive Data Scheduling (ADS), a dual-level data scheduling framework that combines adaptive sampling across semantic clusters with policy-boundary sample selection. At the cluster level, ADS organizes samples according to semantic patterns and adapts the inter-cluster sampling distribution to prioritize clusters within the policy's current reach. At the sample level, ADS tracks prompts near the policy's capability boundary within each cluster to obtain informative relative advantages. Experimental results across three LLMs and seven reasoning benchmarks demonstrate that ADS improves average accuracy by 5.5% over Group Relative Policy Optimization (GRPO). Notably, ADS consistently improves RL methods with different objective designs, highlighting its potential as a general data scheduling strategy. The source code is available at: https://github.com/Richard-zrx/ADS.
