---
title: "RoboMATCH: Monitoring-Augmented Task and Control Hierarchy for Adaptive Multi-Timescale Coordination in Generalist Robot Manipulation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40428"
tags: ["RoboMATCH", "监测增强", "任务控制分层"]
---

# RoboMATCH: Monitoring-Augmented Task and Control Hierarchy for Adaptive Multi-Timescale Coordination in Generalist Robot Manipulation

提出监测增强的多时间尺度机器人控制框架，六任务平均分从0.338升至0.683。

[阅读原文](https://arxiv.org/abs/2611.40428)

## 内容

arXiv:2611.40428v1 Announce Type: cross
Abstract: While general-purpose large models increasingly demonstrate the ability to directly generate robot actions, their high inference latency creates a fundamental timescale dilemma in continuous physical execution: short execution horizons incur prohibitive decision overhead, whereas fixed long horizons suffer from open-loop blindness during fine-grained contact or unexpected anomalies. To resolve this conflict, we propose MATCH (Monitoring-Augmented Task and Control Hierarchy), a closed-loop multi-timescale framework for direct end-effector control that dynamically adapts high-level decision frequency to low-level physical states. Within MATCH, a single generalist model jointly synthesizes reusable subtask plans, multi-granularity action batches, and executable task-conditioned monitoring criteria. During execution, a lightweight local monitor evaluates physical conditions at control-step resolution, sustaining long-horizon execution in stable free-space phases while triggering immediate mid-batch interruption and feedback-driven replanning upon anomalies or fine-alignment needs. Evaluated across six RoboDojo manipulation tasks, MATCH boosts the average task score from 0.338 to 0.683 while reducing action decision batches by 24.6%, outperforming direct model control even with lower reasoning effort. Ablations confirm that these gains stem from the tight closed-loop coupling of planning, adaptive horizons, and runtime monitoring rather than merely reducing query frequency.
