---
title: "Learning from Interaction Experience via Localized Context Distillation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21427"
tags: ["LoCD", "局部上下文蒸馏", "经验学习"]
---

# Learning from Interaction Experience via Localized Context Distillation

论文提出局部上下文蒸馏 LoCD，只让教师重写学生轨迹中的关键片段，在数学、代码与 Agent 任务上稳定优于基线。

[阅读原文](https://arxiv.org/abs/2610.21427)

## 内容

arXiv:2610.21427v1 Announce Type: new
Abstract: Learning from interaction experience is essential for enabling large language models to continually improve during deployment. Context distillation offers a promising path: privileged information extracted from experience is provided to a teacher, whose behavior is then distilled into a student model that has no access to it. However, both existing forms of context distillation have limitations. Off-policy context distillation trains the student on teacher-generated trajectories and thus suffers from exposure bias; whereas on-policy context distillation trains on the student's own rollouts, whose states are often uninformative and fail to convey behaviors the student cannot yet produce. To resolve this dilemma, we introduce Localized Context Distillation (LoCD). LoCD first localizes the critical spans of a student trajectory that require revision. The teacher then regenerates only these spans from the student's own prefix, and the student is trained on the regenerated segments. LoCD thereby concentrates learning on the most informative states while keeping exposure bias low. Extensive experiments across math reasoning, code generation, and agent tasks demonstrate that LoCD consistently outperforms strong baselines and achieves more stable training with smaller and sparser parameter updates.
