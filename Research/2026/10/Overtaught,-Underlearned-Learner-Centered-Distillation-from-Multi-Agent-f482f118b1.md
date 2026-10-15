---
title: "Overtaught, Underlearned: Learner-Centered Distillation from Multi-Agent Discussion"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.16543"
tags: ["FAR蒸馏", "多智能体讨论", "学习者中心"]
---

# Overtaught, Underlearned: Learner-Centered Distillation from Multi-Agent Discussion

提出FAR学习者中心蒸馏方法，折叠讨论解、按学生状态补课，在两个学生和四项推理任务上优于全图蒸馏。

[阅读原文](https://arxiv.org/abs/2610.16543)

## 内容

arXiv:2610.16543v1 Announce Type: new
Abstract: Multi-agent discussion produces reasoning collaboratively, while deployment still relies on a smaller student that must answer alone. Full-graph distillation transfers such discussions by treating each correct solution as a separate training target, but what teachers provide need not match what the student learns. This mismatch appears in two ways: several correct solutions may amount to the same lesson in the student's representation (over-teaching), while some training questions remain missed after learning (under-learning). We quantify both with rates that are high on discussion graphs. To address them, we introduce FAR (Fold--Attempt--Revisit), a learner-centered distillation procedure that organizes supervision around the student's own state. Before training, FAR folds solutions within each discussion state into representative lessons. After training, the student's own attempts identify missed questions, while poorly represented clusters indicate where folding may have lost useful variation; FAR then writes targeted lessons from retained discussion contexts. Across two students and four reasoning tasks, FAR outperforms full-graph distillation with far fewer training targets and lower under-learning. Further analyses examine the behavior of FAR and the sources of its gains. Overall, the results show that organizing discussion supervision around the student can make distillation both more effective and more efficient.
