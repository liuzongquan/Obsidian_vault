---
title: "Waypoint-OPD: Transferring RL-Induced Policy Shifts via Gated On-Policy Distillation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21601"
tags: ["Waypoint-OPD", "策略蒸馏", "RL"]
---

# Waypoint-OPD: Transferring RL-Induced Policy Shifts via Gated On-Policy Distillation

提出Waypoint-OPD用中间教师检查点比较早晚策略偏移方向，门控端点偏移，在六个领域-学生设置中均取得最高分。

[阅读原文](https://arxiv.org/abs/2610.21601)

## 内容

arXiv:2610.21601v1 Announce Type: cross
Abstract: Policy-shift distillation reuses the difference between a teacher's log probabilities before and after reinforcement learning (RL) as supervision on student-generated trajectories. However, this endpoint policy shift cannot reveal whether local action preferences evolved consistently during teacher training. The same endpoint shift can result from early and late shifts that reinforce or partially cancel each other. We investigate whether agreement between early and late teacher policy shifts can guide selective transfer. We introduce Waypoint-guided On-Policy Distillation (Waypoint-OPD), which uses an intermediate teacher checkpoint from the same RL run to compare early and late shifts in relative action preferences at student-visited prefixes. We gate the endpoint shift according to the directional agreement between the early and late shifts, suppressing it when they point in opposing directions. Compared with endpoint-only transfer, our method requires only one additional frozen-teacher scoring pass. Using RL-trained Qwen3-4B teachers, we evaluate our method with Qwen3-8B, Qwen3-14B, and Qwen3-30B-A3B as student models in mathematical and code reasoning. In all six domain--student settings, Waypoint-OPD achieves the highest domain-average score among the compared distillation methods. Ablations with the Qwen3-8B student show that removing or shuffling gates reduces mathematical reasoning performance. These results support the use of directional agreement between early and late teacher policy shifts to weight the endpoint shift during student training.
