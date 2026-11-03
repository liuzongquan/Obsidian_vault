---
title: "OC-OPD: Observation-coordinated Supervision for On-Policy Distillation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.01965"
tags: ["OC-OPD", "在线蒸馏", "KL散度"]
---

# OC-OPD: Observation-coordinated Supervision for On-Policy Distillation

提出OC-OPD，用四观测矩阵协调正反向KL监督，在数学推理及跨分布任务上提升在线蒸馏效果。

[阅读原文](https://arxiv.org/abs/2611.01965)

## 内容

arXiv:2611.01965v1 Announce Type: cross
Abstract: Reverse and forward Kullback--Leibler (KL) divergences provide complementary supervision in on-policy distillation: reverse KL refines the student's active token rankings, and forward KL allocates mass to teacher-supported candidates. At student-generated prefixes, we form a four-observation matrix by treating the student and teacher as both candidate sources and evaluators. The diagonal self-observations measure uncertainty, while source-centered cross-observations recover the two KL objectives. We establish an exact identity equating the Fisher inverse-metric coupling of their logit gradients with the sum of these contrasts, yielding a common local descent direction for distinct positive distributions. Observation-coordinated on-policy distillation (OC-OPD) uses observations to set preferences, closed-form bargaining to coordinate gradients, and distributional discrepancy to scale the update. Across three heterogeneous student settings (non-thinking generation, thinking generation, and base-model initialization), OC-OPD achieves strong gains in mathematical reasoning and transfers effectively to out-of-distribution scientific question answering and code generation. Our code is publicly available at: https://github.com/RuoranXu/OC-OPD.
