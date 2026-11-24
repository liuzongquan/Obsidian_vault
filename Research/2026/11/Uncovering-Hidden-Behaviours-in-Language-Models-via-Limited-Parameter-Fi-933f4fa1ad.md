---
title: "Uncovering Hidden Behaviours in Language Models via Limited-Parameter Finetuning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30672"
tags: ["隐藏行为", "LoRA", "对齐审计"]
---

# Uncovering Hidden Behaviours in Language Models via Limited-Parameter Finetuning

提出有限参数微调LPF，仅训练3-25% LoRA参数即可揭示标准行为评估无法发现的模型隐藏行为。

[阅读原文](https://arxiv.org/abs/2611.30672)

## 内容

arXiv:2611.30672v1 Announce Type: new
Abstract: Large language models can have behaviours which only arise in hard-to-anticipate contexts. These hidden behaviours pose a challenge to alignment audits, which seek to uncover problematic model behaviour but are limited by the scenarios the auditor can anticipate. To address this challenge, we explore limited-parameter finetuning (LPF) on examples of a target behaviour. While training 3-25% of LoRA parameters, LPF reveals whether the model has a hidden behaviour, even when standard behavioural evaluations cannot. LPF succeeds on a suite of model organisms with hidden behaviours (8-14B parameters), and also surfaces naturally occurring hidden behaviours in open-weight models (27-35B parameters). LPF can thus distinguish between models which appear behaviourally identical to an auditor, and does not require the context in which the hidden behaviour surfaces. LPF provides a novel affordance that may be useful for auditing frontier AI models. However, we do not evaluate LPF against baselines in a realistic auditing setting, so further work is needed to determine its practicality.
