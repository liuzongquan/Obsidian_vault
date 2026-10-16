---
title: "Training-Free On-Policy Distillation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.22236"
tags: ["免训练蒸馏", "On-Policy蒸馏", "模型融合"]
---

# Training-Free On-Policy Distillation

提出免训练在策略蒸馏，仅用前向传播和最小二乘解融合专家模型，在七个数学与代码基准保留大部分增益。

[阅读原文](https://arxiv.org/abs/2610.22236)

## 内容

arXiv:2610.22236v1 Announce Type: cross
Abstract: On-policy distillation consolidates specialist models into one student at the price of rollouts, teacher passes and gradient steps for every teacher. We show that the consolidation does not need training: with forward passes only, the capabilities of separately tuned specialists can be aggregated into one model that is, on average, more accurate than either specialist alone. When specialists share a base model, distillation has an exact layer-wise solution: each linear layer of the fused model must reproduce every specialist's output on the inputs that specialist receives while reading its own answers, a least-squares problem whose solution needs only the second moments of those inputs. One forward pass over a few hundred rollouts provides them. We call this training-free on-policy distillation (\method). What the rollouts contain matters more than the solver: answers truncated in repetition loops are few among a mathematics specialist's rollouts but carry a large share of their tokens, and removing them lifts the fused model on AIME25 from task arithmetic's level to the specialist's at matched precision. On Olmo~3 7B, a few GPU-hours of forward computation per specialist yield a generalist that keeps most of each specialist's gain on each of seven mathematics and code benchmarks.
