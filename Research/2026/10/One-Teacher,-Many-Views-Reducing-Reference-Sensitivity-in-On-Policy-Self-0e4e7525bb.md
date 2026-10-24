---
title: "One Teacher, Many Views: Reducing Reference Sensitivity in On-Policy Self-Distillation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-24T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30880"
tags: ["MCPD", "自蒸馏", "参考敏感性"]
---

# One Teacher, Many Views: Reducing Reference Sensitivity in On-Policy Self-Distillation

提出MCPD，将特权上下文建模为多份参考视图的分布并蒸馏边缘教师分布，缓解参考诱导目标不稳定。

[阅读原文](https://arxiv.org/abs/2610.30880)

## 内容

arXiv:2610.30880v1 Announce Type: cross
Abstract: On-policy self-distillation (OPSD) improves reasoning by training a model on its own trajectories with dense token-level supervision from a privileged copy conditioned on a reference solution. Existing methods typically use a single teacher distribution conditioned on the complete reference. We identify a limitation of this formulation: a reference is only one realization of the reasoning process. Although it provides evidence about the answer, it also encodes an ordering, phrasing, and solution path. Full-reference conditioning can therefore produce correct targets that depend excessively on information unavailable to the student at inference. We show that replacing one valid reference with another, while holding the problem and student state fixed, can substantially alter the teacher distribution, a phenomenon we call reference-induced target instability. To address this instability, we introduce Monte Carlo Privileged Distillation (MCPD), which models privileged context as a distribution over partial reference views and distills the marginal teacher distribution. MCPD evaluates the teacher under multiple views and averages the resulting next-token distributions. We show that this probability-space average is the exact target induced by minimizing the expected teacher-to-student KL divergence over privileged views. Across mathematical and scientific reasoning benchmarks, we show that MCPD produces more reference-consistent supervision and consistently improves over full-reference OPSD.
