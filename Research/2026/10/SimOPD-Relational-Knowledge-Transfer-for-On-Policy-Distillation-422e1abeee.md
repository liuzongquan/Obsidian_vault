---
title: "SimOPD: Relational Knowledge Transfer for On-Policy Distillation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.23306"
tags: ["SimOPD", "在线策略蒸馏", "相似度迁移"]
---

# SimOPD: Relational Knowledge Transfer for On-Policy Distillation

SimOPD用学生生成响应的相似度分布迁移教师内部知识，同架构与跨架构平均分别提升2.6与3.1点。

[阅读原文](https://arxiv.org/abs/2610.23306)

## 内容

arXiv:2610.23306v1 Announce Type: cross
Abstract: A key challenge in on-policy distillation (OPD) is extracting effective supervision from teacher knowledge. Supervision from token probabilities may underutilize internal knowledge, while direct hidden-state matching forces the student to shift to the teacher's feature space and complicates cross-architecture transfer. Inspired by contrastive learning's use of relationships between instances, we propose \textbf{SimOPD} to transfer teacher internal knowledge through response similarities. Specifically, SimOPD uses paired memory banks of student-generated responses to extract supervision from the teacher's internal representations as similarity distributions. The student then matches these distributions within its own representation space, retaining representational freedom and removing the need for cross-model projection. Extensive experiments show that SimOPD improves the overall average over the strongest baselines by up to 2.6 and 3.1 percentage points in same- and cross-architecture settings.
