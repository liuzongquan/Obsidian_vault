---
title: "Contrastive On-Policy Distillation via Dual-Branch Supervision"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28359"
tags: ["cOPD", "在线策略蒸馏", "数学推理"]
---

# Contrastive On-Policy Distillation via Dual-Branch Supervision

提出对比式在线策略蒸馏cOPD，用强弱教师与学生三方对比，数学推理Pass@16最高提升7.51%。

[阅读原文](https://arxiv.org/abs/2611.28359)

## 内容

arXiv:2611.28359v1 Announce Type: new
Abstract: For on-policy distillation (OPD), more capable models are a natural choice as teachers. However, higher task performance does not necessarily imply greater teachability. A controlled token intervention study suggests that even a model weaker than the student can serve as an informative contrastive reference. Building on this observation, we propose Contrastive On-Policy Distillation (cOPD), which provides dual branch supervision by contrasting strong teacher, weak teacher, and student predictions at student generated prefixes. Our analysis explains how this three way comparison helps select token candidates associated with better or worse reasoning outcomes under an idealized model. We evaluate cOPD across diverse teacher student configurations spanning different training stages, parameter scales, and model families, on tasks including mathematical reasoning, instruction following, and question answering with abstention. cOPD achieves the best or top-tier performance among the evaluated baselines across all three tasks, improving overall Pass@16 on mathematical reasoning by up to 7.51\% over the strongest baseline. Further analyses show that cOPD suppresses undesirable response patterns and suggest that it facilitates exploration.
