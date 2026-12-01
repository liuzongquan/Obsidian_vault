---
title: "Fork Preference Distillation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39843"
tags: ["FPD", "偏好蒸馏", "决策分叉"]
---

# Fork Preference Distillation

提出分叉偏好蒸馏FPD，在决策分叉处用Bradley-Terry软标签监督，Qwen3学生平均提升3.0与8.4分。

[阅读原文](https://arxiv.org/abs/2611.39843)

## 内容

arXiv:2611.39843v1 Announce Type: cross
Abstract: In sampled-token on-policy distillation (OPD), the teacher scores only the token the student chose on its own rollout. Discouraging an unfavorable choice leaves open what should replace it, giving little direct feedback when the student rarely tries the teacher's preferred alternative. Fork Preference Distillation (FPD) addresses this limitation at decision forks, prefixes where a strong teacher and a frozen foil policy rank different next tokens first. At each fork, FPD augments standard OPD with a soft-label Bradley-Terry loss matching the strong teacher's conditional odds over the two candidates, even when the student samples neither. In three-domain multi-teacher distillation across math, code, and instruction following, FPD reuses a specialist from another domain as the cross-domain foil. In a two-token model, FPD preserves the strong teacher's distribution as the stationary target; for fixed teacher odds and step size, raising the preferred token's probability from $\epsilon$ to at least $1/2$ takes $\Theta(1/(\epsilon\log(1/\epsilon)))$ gradient steps under vanilla OPD versus $O(\log(1/\epsilon)/\lambda)$ under FPD ($\lambda > 0$, $\epsilon \to 0$). With Qwen3-1.7B students and 4B/8B teachers, FPD improves the seven-benchmark average over vanilla OPD by 3.0 and 8.4 points at matched steps; with Qwen3-4B specialists across three domains, FPD gains 4.6 points and stays stable over 240 updates, whereas vanilla OPD degenerates after about 180.
