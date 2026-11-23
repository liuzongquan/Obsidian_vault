---
title: "Don't Discard Your Rollouts: Reusing Teacher RL Traces for Student Distillation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26803"
tags: ["RL轨迹复用", "蒸馏", "GRPO"]
---

# Don't Discard Your Rollouts: Reusing Teacher RL Traces for Student Distillation

复用教师GRPO轨迹做学生蒸馏，按通过率排序与似然筛选达到与标准蒸馏相当效果。

[阅读原文](https://arxiv.org/abs/2611.26803)

## 内容

arXiv:2611.26803v1 Announce Type: cross
Abstract: RL post-training methods such as PPO and GRPO are computationally expensive, with substantial resources devoted to sampling rollouts, which contain multiple completions per prompt along with their respective rewards. Canonical distillation, however, discards these traces and uses more compute to regenerate data from the final teacher. We ask if and how we can reuse the saved teacher RL rollouts to distil student models. Reusing rollouts is non-trivial: naive SFT on the rollouts underperforms canonical distillation, and naive DPO, while performant, is unstable, collapsing on weaker students. We show that treating rollout reuse as a data selection problem using metadata already recorded during GRPO substantially reduces this gap. We use prompt pass rates to order the data, using the easiest prompts for an SFT warm start prior to using mixed-success prompts for DPO. For each prompt, we use saved teacher log-likelihoods as a proxy for selecting student-compatible completions. Across mathematical reasoning and Python coding tasks, with students from multiple model families, our two-stage recipe achieves comparable average performance to canonical distillation, while incurring no additional inference cost for dataset construction.
