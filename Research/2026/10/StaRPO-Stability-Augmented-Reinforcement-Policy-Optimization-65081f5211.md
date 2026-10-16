---
title: "StaRPO: Stability-Augmented Reinforcement Policy Optimization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2604.08905"
tags: ["StaRPO", "强化学习", "推理稳定性"]
---

# StaRPO: Stability-Augmented Reinforcement Policy Optimization

提出StaRPO框架，用自相关函数与路径效率度量推理稳定性并融入奖励，在四个推理基准上提升答案准确率与逻辑稳定性。

[阅读原文](https://arxiv.org/abs/2604.08905)

## 内容

arXiv:2604.08905v2 Announce Type: replace
Abstract: Reinforcement learning (RL) is effective in enhancing the accuracy of large language models in complex reasoning tasks. Existing RL policy optimization frameworks rely on final-answer correctness as feedback signals and rarely capture the internal logical structure of the reasoning process. Consequently, the models would generate fluent and semantically relevant responses but logically inconsistent, structurally erratic, or redundant. To this end, we propose StaRPO, a stability-augmented reinforcement learning framework that explicitly incorporates reasoning stability into the optimization objective. Our StaRPO decomposes stability into two computable lightweight metrics: the Autocorrelation Function (ACF) to evaluate local step-to-step coherence, and Path Efficiency (PE) to evaluate global goal-directedness of the reasoning trajectory. These stability rewards are combined with task rewards to provide complementary and process-aware feedback. We validate the effectiveness of using ACF and PE rewards by showing their correlation with logic errors on two backbone models. Experiments on four reasoning benchmarks show that StaRPO consistently outperforms compared baselines and can enhance both final-answer accuracy and logical stability.
