---
title: "SCAR: Stage-Contracted Adaptation and Refinement of Executable Code Policies for Robot Manipulation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01225"
tags: ["SCAR", "代码策略", "机器人操作"]
---

# SCAR: Stage-Contracted Adaptation and Refinement of Executable Code Policies for Robot Manipulation

提出SCAR框架，用阶段契约与状态谓词管理可执行代码策略，在RoboDojo-Sim与双臂机器人上提升任务完成率。

[阅读原文](https://arxiv.org/abs/2612.01225)

## 内容

arXiv:2612.01225v1 Announce Type: new
Abstract: Executable code policies offer a transparent representation for robot manipulation, yet multi-stage tasks often fail when an action completes locally while leaving the physical workspace unready for the next step. We introduce SCAR, a framework that combines stage contracts with feedback-driven policy adaptation and refinement across simulation, physical hardware, and trajectory generation. SCAR binds manipulation skills to typed interfaces and state predicates in a central registry. In its stage-ready runtime, stage transitions are governed by typed receipts that certify completed subgoals and fresh-state checks that verify gripper availability, object ownership, and scene stability before the next stage begins. An episode ledger tracks verified progress and remaining resource budgets, allowing the agent to cancel blocked tails and replan directly from the current scene without resetting completed work. Across 6,300 initial episodes in RoboDojo-Sim spanning five capability dimensions and three random seeds, targeted skill and prompt refinement with selective near-success restart increases macro success from 34.37% to 36.12% (+111 successful episodes) and achieves the highest Precision success rate (35.83%) among the compared methods. On a dual-arm Cobot Magic robot, visual-feedback code generation improves task completion from 0/10 to 8/10 unassisted trials following human-guided pre-evaluation refinement. Finally, we demonstrate that SCAR can distill a single teleoperated demonstration into a layout-parameterized trajectory generator through offline scene reasoning, producing trajectories used for downstream Vision-Language-Action (VLA) training.
