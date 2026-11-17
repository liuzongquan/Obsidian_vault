---
title: "Rethinking Offline On-Policy Distillation: From Scalar Advantages to Distributional Supervision"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18648"
tags: ["DistOPD", "离线蒸馏", "智能体检索"]
---

# Rethinking Offline On-Policy Distillation: From Scalar Advantages to Distributional Supervision

发现离线on-policy蒸馏在智能体检索中劣于SFT起点，提出DistOPD用分布式监督，达到与在线OPD相当的性能。

[阅读原文](https://arxiv.org/abs/2611.18648)

## 内容

arXiv:2611.18648v1 Announce Type: cross
Abstract: On-policy distillation (OPD) transfers teacher capabilities through token-level feedback on student-generated trajectories, but repeatedly evaluating fresh rollouts with the teacher is computationally expensive. Offline methods such as Lightning OPD reduce this cost by caching recorded tokens' teacher log-probabilities on fixed reference rollouts. By extending the idea to a multi-turn agentic search setup, we find that it consistently underperforms the SFT starting point trained by the same teacher. We empirically observe greater teacher--reference mismatch than in mathematical reasoning and post-training distributional flattening, and theoretically show that scalar advantage supervision on fixed rollouts admits solutions with flattened output distributions under suitable conditions. Motivated by these findings, we propose Distributional On-Policy Distillation (DistOPD), a simple yet effective offline OPD method that retains candidate-token probabilities from both reference and teacher at selected positions and aggregates the remaining parts into a residual token. On agentic search, DistOPD achieves performance comparable to online OPD while improving student--teacher alignment and using training GPU-hours comparable to Lightning OPD.
