---
title: "Condition-Contrastive Extrapolation for On-Policy Distillation of Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21195"
tags: ["CCE-OPD", "在线蒸馏", "条件对比"]
---

# Condition-Contrastive Extrapolation for On-Policy Distillation of Language Models

提出条件对比外推在线蒸馏CCE-OPD，将教师偏好无效续写的比例从27.0%降至16.0%，六个数学基准平均提升1.6至1.95个百分点。

[阅读原文](https://arxiv.org/abs/2610.21195)

## 内容

arXiv:2610.21195v1 Announce Type: new
Abstract: On-policy distillation (OPD) improves a student language model by training on its own generated trajectories with supervision from a stronger teacher. However, when conditioned on student-generated prefixes, the teacher can favor invalid continuations that violate the question's premises, causing OPD to encourage erroneous reasoning steps. As a remedy, we introduce Condition-Contrastive Extrapolated On-Policy Distillation (CCE-OPD), which makes teacher supervision sensitive to question conditions. CCE-OPD incorporates (1) a fixed-prefix comparison in which the same frozen teacher evaluates the complete question and a counterpart with a selected condition masked, and (2) a bounded log-probability contrast that reweights the teacher distribution into an auxiliary distillation target. On 200 diagnostic reasoning states, condition contrast reduces the rate of preferring invalid continuations from 27.0% to 16.0%. Extensive experiments across six mathematical benchmarks show that CCE-OPD improves avg@8 over OPD by an average of 1.60 and 1.95 percentage points when distilling Qwen3-8B into 0.6B and 1.7B students, respectively. It also achieves the strongest results on four transfer benchmarks.
