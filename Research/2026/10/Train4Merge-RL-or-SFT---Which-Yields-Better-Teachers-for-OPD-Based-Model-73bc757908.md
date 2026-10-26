---
title: "Train4Merge: RL or SFT---Which Yields Better Teachers for OPD-Based Model Merging?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.32303"
tags: ["模型合并", "在线蒸馏", "RL教师"]
---

# Train4Merge: RL or SFT---Which Yields Better Teachers for OPD-Based Model Merging?

对比SFT与RL训练的教师用于在线策略蒸馏合并，Qwen3.5-9B上RL教师给出更强学生与更高性能恢复。

[阅读原文](https://arxiv.org/abs/2609.32303)

## 内容

arXiv:2609.32303v3 Announce Type: replace
Abstract: Domain experts trained from a shared checkpoint can transfer their specialized capabilities to a single student through on-policy distillation (OPD). Existing research primarily focuses on improving this merging process, while the algorithms used to train the experts have received limited systematic comparison. We investigate which training algorithm produces teachers better suited to OPD through controlled single-teacher comparisons of supervised fine-tuning (SFT) and reinforcement learning (RL) across Agentic, Reasoning, and Perception. We further examine whether this advantage extends to multi-teacher OPD (MOPD). Teachers and students share the same Qwen3.5-9B initialization, and the two teacher types are compared at similar task performance. Our single-teacher experiments show that RL teachers yield stronger students and higher recovery of teacher performance gains across all three domains. In MOPD, the RL teacher group also yields a student with a higher three-domain mean score and higher overall teacher gain recovery than the SFT teacher group. Our further analysis shows that RL teachers undergo smaller parameter displacements from the shared initialization than SFT teachers. Teacher--student Top-K overlap also increases faster early in OPD or remains consistently higher with RL teachers than with SFT teachers. These findings support the hypothesis that RL teachers' smaller departures from the student's starting point facilitate learning through OPD, resulting in stronger students.
