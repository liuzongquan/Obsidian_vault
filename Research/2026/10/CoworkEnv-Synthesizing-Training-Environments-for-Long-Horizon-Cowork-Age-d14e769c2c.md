---
title: "CoworkEnv: Synthesizing Training Environments for Long-Horizon Cowork Agents"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 83
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24960"
tags: ["CoworkEnv", "长程协作", "训练环境"]
---

# CoworkEnv: Synthesizing Training Environments for Long-Horizon Cowork Agents

提出CoworkEnv合成协作训练环境，SFT使8B模型在Claw-Eval提升17.5分。

[阅读原文](https://arxiv.org/abs/2610.24960)

## 内容

arXiv:2610.24960v1 Announce Type: cross
Abstract: AI coworkers must coordinate tools, communicate across turns, and act on changing workspace state while respecting workflow constraints. Constructing training experience for these capabilities requires coherent requests, service records, tool interfaces, and grading checks. We present CoworkEnv, a capability-guided framework for synthesizing executable training environments for AI coworkers. Workflow requirements guide task construction, and programmatic validation with feedback repair checks generated specifications and grading behavior. Teacher executions yield curated demonstrations for supervised fine-tuning (SFT), while student interactions provide rollouts and rewards for reinforcement learning (RL). Using these resources, we train compact PocketWorker models. For Qwen3-VL-8B-Instruct, SFT raises the mean score from 46.6 to 64.1 on Claw-Eval, including a 31.9-point gain on Multi-turn tasks. An SFT-only extension to ClawMark demonstrates applicability across coworker benchmarks. We further compare RL training dynamics across configurations that vary reward processing and credit assignment. Improving training rewards provide preliminary evidence that the constructed environments support policy optimization.
