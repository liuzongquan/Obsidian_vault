---
title: "On-Policy Transition Distillation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28048"
tags: ["OPTD", "在线策略蒸馏", "层级过渡"]
---

# On-Policy Transition Distillation

提出在线策略过渡蒸馏OPTD，在最终层分布匹配之外对齐师生逐层对数概率增量，三个主干八个基准上综合最优，三领域蒸馏可恢复师生能力差距约90%。

[阅读原文](https://arxiv.org/abs/2610.28048)

## 内容

arXiv:2610.28048v1 Announce Type: cross
Abstract: On-policy distillation (OPD) consolidates expert capabilities into a single student by matching teacher and student final-layer distributions on student-generated rollouts. We investigate whether depthwise prediction transitions, the changes in predictions between layers, can provide additional task-relevant supervision. Our diagnostic study finds that stronger teacher--student agreement in intermediate transitions is associated with higher answer correctness within questions, with correct responses exhibiting lower mean transition KL across all measured intermediate layer pairs. These observations motivate On-Policy Transition Distillation (OPTD), which augments final-layer distribution matching by aligning teacher and student layer-to-layer log-probability increments on student-generated rollouts. Evaluations across three backbones and eight benchmarks spanning mathematics, coding, and instruction following show that OPTD achieves the best or tied-best overall performance in both dual- and three-domain distillation. In the three-domain setting, OPTD recovers $\approx 90\%$ of the overall teacher--student capability gap, compared with $\approx 75\%$ for OPD.
