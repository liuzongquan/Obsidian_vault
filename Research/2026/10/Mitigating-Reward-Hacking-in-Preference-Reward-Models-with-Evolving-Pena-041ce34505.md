---
title: "Mitigating Reward Hacking in Preference Reward Models with Evolving Penalties"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26496"
tags: ["Dynalize", "奖励破解", "偏好奖励模型"]
---

# Mitigating Reward Hacking in Preference Reward Models with Evolving Penalties

提出Dynalize，在策略训练中异步生成针对不良行为的惩罚项，抑制偏好奖励模型被破解并提升下游表现。

[阅读原文](https://arxiv.org/abs/2610.26496)

## 内容

arXiv:2610.26496v1 Announce Type: new
Abstract: Reinforcement learning for language models has moved from preference reward models to verifiable rewards, which sustain much longer optimization. Preference models are prone to reward hacking: the policy raises their score without improving response quality, or even while degrading it. Yet for open-ended tasks, where quality can neither be verified nor fully written down as rubrics, they remain valuable. We introduce Dynalize, which mitigates reward hacking online, during policy training. Periodically and asynchronously, a language model analyzes training rollouts and writes penalties for undesirable behaviors that the reward model appears to reward; a judge applies them to every rollout. In clinical counseling and creative writing, training on the reward model alone raises its score continuously but ultimately leads to a decline in external benchmarks. Dynalize sustains longer training and results in improved downstream performance. For example, we find that our method suppresses patterns incentivized by preference models that, without penalties, spread to most responses, and even to the model's reasoning, which the reward model does not explicitly score. Furthermore, we show that its gains hold in multi-turn training, and even after we retrain the reward model on the discovered behaviors.
