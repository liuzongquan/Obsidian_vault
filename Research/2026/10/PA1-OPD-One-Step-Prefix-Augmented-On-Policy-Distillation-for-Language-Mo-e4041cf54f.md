---
title: "PA1-OPD: One-Step Prefix-Augmented On-Policy Distillation for Language Model Pretraining"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19601"
tags: ["PA1-OPD", "在线策略蒸馏", "预训练蒸馏"]
---

# PA1-OPD: One-Step Prefix-Augmented On-Policy Distillation for Language Model Pretraining

提出PA1-OPD，在语料路径蒸馏基础上加入每个选中prefix一次学生采样转移后的教师反馈，在C4、PG-19、Pile上所有评测检查点的交叉熵均优于纯KD。

[阅读原文](https://arxiv.org/abs/2610.19601)

## 内容

arXiv:2610.19601v1 Announce Type: new
Abstract: Knowledge distillation (KD) improves language-model pretraining by matching teacher distributions at corpus prefixes, but provides no direct supervision at contexts induced by student predictions. We introduce PA1-OPD, which augments corpus-path distillation with teacher feedback after one student-sampled transition per selected prefix. This expands the supervised states while retaining next-token prediction and corpus-path KD. Data-anchored roots support parallel sampling, and differentiable tree attention shares prefix computation without changing inference. In two continued-pretraining settings, full coverage improves held-out cross-entropy over KD across C4, PG-19, and Pile at every evaluated checkpoint. In Stage2, selecting the 10% of roots with highest student surprisal adds 48.85% to KD's Macro cross-entropy gain over next-token training. Gains remain when branch supervision excludes successor states already on the corpus path, supporting the value of feedback beyond observed contexts. Additional depth or breadth improves aggregate results at unchanged per-term supervision weight, with benefits varying by corpus. These findings support local student-induced supervision as a complement to pretraining distillation.
