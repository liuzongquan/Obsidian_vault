---
title: "TEEM: Task-Guided Event Evidence Memory for Long-Horizon Manipulation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37109"
tags: ["TEEM", "VLA记忆", "长时程操作"]
---

# TEEM: Task-Guided Event Evidence Memory for Long-Horizon Manipulation

提出TEEM任务引导事件证据记忆，为长时程机器人操作VLA策略采样任务相关视觉证据。

[阅读原文](https://arxiv.org/abs/2611.37109)

## 内容

arXiv:2611.37109v1 Announce Type: new
Abstract: Memory remains a challenge in long-horizon robotic manipulation, particularly for VLA policies that must rely on visual information that may disappear before a later action requires it. We introduce \textbf{TEEM} (\emph{Task-Guided Event Evidence Memory}), which uses subtask-linked targets to guide the sampling of task-relevant visual evidence. At initialization, a VLM planner organizes the instruction into ordered, subtask-linked targets and evidence descriptions. During execution, we use motion prominence $P$ to identify observations near deceleration-to-stability transitions, target-conditioned visual quality $Q$ evaluates the active target regions, and temporal stability $S$ selects a representative RGB observation for each plan node. TEEM supplies these observations through the receiving policy's native memory pathway without changing its backbone or action-generation mechanism. We evaluate TEEM with MemoryVLA on LIBERO-Long, with EventVLA on RoboTwin-MeM, and on three physical-robot tasks. On LIBERO-Long, TEEM matches or improves success on every evaluated task, raising mean success from 90.0\% to 91.8\% on Long-10 and from 93.4\% to 94.2\% on the selected Long-90 subset. On RoboTwin-MeM, TEEM reaches an 86.0\% mean success rate, compared with 77.1\% for EventVLA under the same evaluation. On a DOBOT CR5V, TEEM also achieves remarkable improvement with the 5$\pi\_{0.5}$ policy. These results show that TEEM can improve access to earlier visual evidence across distinct VLA memory pathways and physical-robot execution.
