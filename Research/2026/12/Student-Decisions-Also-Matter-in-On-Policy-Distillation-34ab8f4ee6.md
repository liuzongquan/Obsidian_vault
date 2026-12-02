---
title: "Student Decisions Also Matter in On-Policy Distillation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01081"
tags: ["在线策略蒸馏", "知识保持", "SSA"]
---

# Student Decisions Also Matter in On-Policy Distillation

指出在线策略蒸馏会损害学生模型已有能力，提出选择性自锚定SSA减少能力损失。

[阅读原文](https://arxiv.org/abs/2612.01081)

## 内容

arXiv:2612.01081v1 Announce Type: new
Abstract: On-policy distillation (OPD) has emerged as an effective approach for large language model (LLM) self-improvement. However, we identify a overlooked issue: OPD can degrade the student's existing competence. On cases where the student can solve correctly, teacher lead the students to make errors after OPD, hence degrading capabilities the student possessed before distillation. To address this, we propose Selective Self-Anchoring (SSA), a simple yet effective method that protects the student's existing capability. SSA identifies trajectories where the student already produces correct answers, then localizes tokens at which the teacher assigns lower probability than the student, which indicates disagreement with the student's choices. At these positions, SSA adaptively generates a resistance proportional to divergence between teacher and student, reducing the teacher's learning pressure where it conflicts with the student's competence. Extensive experiments on math reasoning tasks across various teacher-student size pairs show that compared to baselines, SSA reduces the loss of the student's existing capabilities during distillation while acquiring more new knowledge, and achieves better performance on multiple test benchmarks.
