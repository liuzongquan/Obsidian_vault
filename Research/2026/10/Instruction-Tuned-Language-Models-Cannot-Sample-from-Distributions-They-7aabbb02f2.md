---
title: "Instruction-Tuned Language Models Cannot Sample from Distributions They Can Describe"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.25292"
tags: ["硅采样", "知识行为分离", "PPA"]
---

# Instruction-Tuned Language Models Cannot Sample from Distributions They Can Describe

发现指令微调模型无法从可描述分布中采样，提出Prompt-Perturbed Argyle将调查误差降低21%。

[阅读原文](https://arxiv.org/abs/2607.25292)

## 内容

arXiv:2607.25292v3 Announce Type: replace
Abstract: Silicon sampling uses language models as proxies for human survey respondents, treating each model call as an independent draw from the persona's response distribution. We show this draw does not exist: instruction-tuned models do not sample from distributions, they collapse to a single output. The same persona on the same question returns the same answer on more than half of items in a public-opinion benchmark, and the model's internal probabilities concentrate on a single option. The failure is associated with, and amplified by, instruction-targeted post-training: instruction-tuned models are worse than their own bases in every family we can compare, the gap widens at each successive post-training stage and with the size of the tuning update, and continued pretraining on non-instruction tokens leaves it unchanged. Yet the knowledge survives: the same model that cannot sample from a distribution can describe it accurately in a single call. We call this gap the KNOWS/DOES split. Exploiting the split, a single call that asks the model to describe the response distribution more than halves the error against human survey data compared to persona aggregation. When per-persona outputs are required, we propose Prompt-Perturbed Argyle (PPA), which reduces the same error by 21%, spreading each persona's answers to mirror real population differences at no added cost.
