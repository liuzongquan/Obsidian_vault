---
title: "ThunderSync: Lossless Acceleration of Agentic Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.05935"
tags: ["ThunderSync", "智能体RL", "梯度流式"]
---

# ThunderSync: Lossless Acceleration of Agentic Reinforcement Learning

提出ThunderSync无策略陈旧地流式计算GRPO与OPD梯度，在SWE-bench等任务上训练提速至1.9倍。

[阅读原文](https://arxiv.org/abs/2610.05935)

## 内容

arXiv:2610.05935v2 Announce Type: replace-cross
Abstract: Language models are moving beyond generating answers to pursuing long-horizon goals in interactive environments. Post-training these agents requires long, heterogeneous trajectories, and synchronous systems leave learner engines idle until rollout and verification finish. To squeeze out these pipeline bubbles, asynchronous training overlaps rollout and learning across updates, but comes at the cost of policy staleness. We introduce ThunderSync, which starts gradient computation as soon as all required inputs are fixed, without policy staleness. For group relative policy optimization (GRPO), ThunderSync computes each trajectory's score gradient as soon as the reward for that trajectory arrives, without waiting for the group. For on-policy distillation (OPD), it computes gradients for each completed agentic turn's teacher-scored actions while tool calls run in the sandbox. We prove that gradient streaming produces the same GRPO and OPD updates as batch-synchronous training, without changing either objective. On SWE-bench Verified and Terminal Bench 4.0, we train models to the same performance up to $1.9 \times$ faster than synchronous training. With zero policy staleness, ThunderSync also outperforms asynchronous training at a fixed budget by up to $2.47$ percentage points.
