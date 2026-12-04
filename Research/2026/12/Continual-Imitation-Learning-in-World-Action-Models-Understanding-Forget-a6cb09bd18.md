---
title: "Continual Imitation Learning in World Action Models: Understanding Forgetting Across Modules"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04886"
tags: ["WISES", "持续模仿学习", "世界动作模型"]
---

# Continual Imitation Learning in World Action Models: Understanding Forgetting Across Modules

系统分析世界动作模型各模块的灾难性遗忘，提出WISES用参数扩展学习任务技能、冻结世界模型，在LIBERO上无回放实现新任务学习与旧任务保持。

[阅读原文](https://arxiv.org/abs/2612.04886)

## 内容

arXiv:2612.04886v1 Announce Type: cross
Abstract: Continual Imitation Learning (CIL) studies how a policy can learn successive tasks while retaining previous skills, yet World Action Models (WAMs) remain susceptible to catastrophic forgetting during sequential adaptation. Replay-free CIL for WAMs remains underexplored. Many WAMs use interconnected modules to interpret observations and instructions, predict future states, and generate actions. Developing replay-free methods for these WAMs requires deciding where to preserve shared knowledge and where to introduce task-specific adaptation, while exploiting their ability to predict future states for CIL. To inform this allocation, we systematically analyze forgetting within individual modules and how it propagates across them. We find that vision-language representations drift and become less distinct across instructions, that both this drift and updates to the action head impair performance on earlier tasks, and that degraded world predictions have little direct effect on action generation. Building on these insights, we propose World-Informed Skill Expansion and Selection (WISES), which uses parameter expansion to learn task-specific skills for context understanding and action generation while sharing a frozen world model. At inference, its two-stage selector retrieves candidate skills using the current instruction and observation, then refines the selection by matching the world model's predicted changes to the dynamics learned for each candidate. Evaluations across WAM architectures on LIBERO demonstrate effective new task learning and retention of prior performance without any replay.
