---
title: "A Novel Approach to Evaluating Evaluation Metrics for Multi-Output Structured Prediction"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.39162"
tags: ["任务不变量", "评测指标", "结构化预测"]
---

# A Novel Approach to Evaluating Evaluation Metrics for Multi-Output Structured Prediction

提出以任务特定不变量为诊断工具评估多输出结构化预测指标，发现施加不变量显著提升分布型指标而传统指标变化甚微。

[阅读原文](https://arxiv.org/abs/2610.39162)

## 内容

arXiv:2610.39162v1 Announce Type: cross
Abstract: In multi-output structured prediction tasks, while only one ground truth label may be provided in the training data, multiple equally valid outputs may be possible, making reliable evaluation a persistent challenge. We postulate that human evaluators implicitly use task-specific invariants, e.g., object boundaries in colorized images or named entities in translations, to judge if an output is acceptable. Under this assumption, we introduce a notion of approximate task-specific invariants and use them as diagnostic tools to evaluate a variety of existing metrics for vision and language tasks. We use these task invariants as part of a framework to systematically test metric reliability by encouraging domain-relevant invariants in model outputs via an augmented loss function. In our experiments, we observe that enforcing invariants with an augmented loss yields substantial improvements in popular distributional metrics while more traditional metrics change only marginally. Through this invariants-driven evaluation, we expose where standard metrics fail to detect meaningful differences, and we highlight the conditions under which distributional metrics succeed or still fall short.
