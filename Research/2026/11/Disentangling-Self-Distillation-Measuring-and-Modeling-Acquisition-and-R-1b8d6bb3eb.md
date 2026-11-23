---
title: "Disentangling Self-Distillation: Measuring and Modeling Acquisition and Retention"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.39494"
tags: ["自蒸馏", "特权上下文", "知识保留"]
---

# Disentangling Self-Distillation: Measuring and Modeling Acquisition and Retention

系统解耦自蒸馏中的采样源、教师耦合和KL方向，分析获取与保留权衡。

[阅读原文](https://arxiv.org/abs/2609.39494)

## 内容

arXiv:2609.39494v2 Announce Type: replace
Abstract: Self-distillation with privileged context adapts a language model from demonstrations by letting the model, once conditioned on a reference response, teach its context-free copy token by token. Our taxonomy reveals existing methods differ along three entangled axes: (i) the rollout source (student or teacher), (ii) the teacher coupling (frozen, or an exponential moving average of the student at some coupling rate) and (iii) the token-level divergence (here, reverse or forward KL), yet these axes are usually studied in fixed combinations and have led to conflicting conclusions. We formalize a unifying framework that covers both self-distillation and classic supervised fine-tuning: we train every combination of the three axes, on Qwen2.5-7B and Ministral-3-3B across ordinary and contradictory tasks, totaling 1,200 adaptation runs, to systematically investigate the impact of the above axes. We propose a controlled model of the same objective to interpret the resulting acquisition-retention trade-offs. We find that (i) the rollout source matters mostly where the task contradicts the pretrained behavior: there teacher rollouts raise acquisition (the accuracy gained on the new task) well above what student rollouts achieve, with almost no change in retention (the change in accuracy on general benchmarks); (ii) the teacher coupling changes acquisition most, on every task: acquisition rises with the coupling rate, then falls past a task-specific rate; (iii) switching the KL direction costs retention in one model but not the other, so which axis to tune first depends on the model. The controlled model reproduces the three trends.
