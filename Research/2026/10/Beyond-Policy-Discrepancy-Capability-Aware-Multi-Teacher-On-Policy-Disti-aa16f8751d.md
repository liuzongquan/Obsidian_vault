---
title: "Beyond Policy Discrepancy: Capability-Aware Multi-Teacher On-Policy Distillation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26950"
tags: ["CA-MOPD", "多教师蒸馏", "能力差距"]
---

# Beyond Policy Discrepancy: Capability-Aware Multi-Teacher On-Policy Distillation

提出能力感知多教师on-policy蒸馏，按验证器估计的能力差距调整各域监督强度。

[阅读原文](https://arxiv.org/abs/2610.26950)

## 内容

arXiv:2610.26950v1 Announce Type: cross
Abstract: Multi-teacher on-policy distillation (MOPD) integrates domain specialists into a shared student, but determining how strongly each teacher should supervise remains challenging. Existing discrepancy-based allocation can assign strong supervision even when the student already matches or exceeds the teacher's task performance, since behavioral mismatch does not necessarily imply a remaining capability deficit. We propose Capability-Aware Multi-Teacher On-Policy Distillation (CA-MOPD), which combines specialist merging with capability-guided allocation to account for what the student has already learned. CA-MOPD first merges reinforcement-learning specialists into a strong student initialization, then uses verifier-estimated teacher--student capability gaps to adjust domain-level distillation strength. Supervision decreases as capability gaps close and increases when estimated student capability regresses, while dense token-level guidance remains provided by the teachers. Across six benchmarks spanning mathematics, code generation, and instruction following, CA-MOPD achieves an average score of 32.22, outperforming naive MOPD, Open-MOPD, and the merged initialization by 0.86, 0.83, and 0.74 points, respectively. Controlled comparisons further support the benefits of merged initialization and capability-gap guidance under matched training budgets.
