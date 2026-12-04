---
title: "See, Plan, Act: Aligning Task Progress and Action Execution in GUI Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05569"
tags: ["SPACE", "GUI强化学习", "信用分配"]
---

# See, Plan, Act: Aligning Task Progress and Action Execution in GUI Reinforcement Learning

SPACE按任务进度与视觉执行反馈做细粒度信用分配，4B与9B任务成功率分别提升14.3与5.7点。

[阅读原文](https://arxiv.org/abs/2612.05569)

## 内容

arXiv:2612.05569v1 Announce Type: new
Abstract: Reinforcement learning (RL) enables GUI agents to learn to complete multi-step tasks using binary task-completion rewards. However, in long-horizon GUI tasks, outcome-based GRPO can reinforce incorrect actions in successful rollouts and penalize useful steps in failed ones. Moreover, identical terminal rewards within a rollout group yield zero advantages. Although step-level process rewards provide finer feedback, auxiliary models add training overhead, and shared step advantages still assign identical credit to sound planning and faulty execution. We propose SPACE (See-Plan-Act Credit Assignment), a fine-grained credit assignment method that requires no additional evaluation models. It uses evidence from online rollouts (See) to assign credit across steps based on task progress (Plan) and calibrate action updates using visual execution feedback within each step (Act). Trained on 844 GUI tasks that we construct with executable state checks and evaluated across four interactive mobile benchmarks, SPACE stabilizes RL training at 4B and improves average task success over GRPO by 14.3 and 5.7 percentage points at 4B and 9B, respectively. At 9B, it exceeds the reported performance of all compared models across the four benchmarks. Code and training data are available at https://github.com/lrandirene/SPACE-GUI.
