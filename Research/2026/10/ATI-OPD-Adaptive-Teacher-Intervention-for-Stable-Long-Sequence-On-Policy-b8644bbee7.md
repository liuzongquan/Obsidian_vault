---
title: "ATI-OPD: Adaptive Teacher Intervention for Stable Long-Sequence On-Policy Distillation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.38160"
tags: ["ATI-OPD", "在线策略蒸馏", "教师干预"]
---

# ATI-OPD: Adaptive Teacher Intervention for Stable Long-Sequence On-Policy Distillation

提出ATI-OPD用教师片段替换早期高分歧前缀，稳定长序列在线策略蒸馏并提升平均准确率。

[阅读原文](https://arxiv.org/abs/2610.38160)

## 内容

arXiv:2610.38160v1 Announce Type: new
Abstract: On-policy distillation (OPD) trains a student on its own responses using token-level feedback from a teacher. As responses grow longer, the student's prefix can depart from the teacher's own reasoning, weakening its feedback on later tokens. Updates based on this feedback can reinforce the same deviations in later responses and destabilize training. Prior approaches such as length control and loss reweighting limit learning from problematic responses but leave their prefixes unchanged. Fixed cutoffs can also discard later reasoning. We propose \textbf{Adaptive Teacher Intervention for On-Policy Distillation (ATI-OPD)} to improve subsequent teacher guidance by revising the student's reasoning prefix. ATI-OPD replaces the earliest high-disagreement segment with a short teacher segment, then lets the student resume its own reasoning from the revised text. To handle renewed disagreement, it excludes persistently divergent suffixes from the distillation loss while retaining useful student continuation. Training diagnostics show less teacher-student disagreement, fewer gradient spikes, and fewer extremely long responses. Across five mathematical reasoning benchmarks and two teacher-student pairs, ATI-OPD improves average student-only accuracy over standard OPD.
