---
title: "Reliable Memory from Unstable Growth: Curating Self-Written Agent Playbooks with Randomized Experiments"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 84
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18427"
tags: ["RBC", "智能体记忆", "随机实验"]
---

# Reliable Memory from Unstable Growth: Curating Self-Written Agent Playbooks with Randomized Experiments

提出随机分块策管RBC，通过随机实验评估经验块效果，提升智能体持久文本记忆平均成功率至66.9。

[阅读原文](https://arxiv.org/abs/2610.18427)

## 内容

arXiv:2610.18427v1 Announce Type: new
Abstract: Persistent textual memory lets language-model agents reuse lessons from past tasks to improve on future multi-step tasks without retraining. Systems such as ACE and Dynamic Cheatsheet keep it as a playbook: lessons the agent writes after each task and reads in its prompt. A key challenge is to decide which lessons improve later tasks. Current systems leave the decision to the agent itself, which makes performance unstable: the same procedure can write a playbook that helps or one that falls up to 69.6 points below no playbook. These findings motivate valuing lessons by their measured effect on task success rather than by the agent's judgment. We propose Randomized Block Curation (RBC), which measures this effect with a randomized experiment on practice tasks. It groups related lessons into blocks large enough to move success measurably and, on each practice task, includes or leaves out every block at random. Random inclusion makes tasks with and without a block comparable, so the gap in their success estimates the block's effect. RBC keeps the blocks that help and, since the same procedure can write a helpful or a harmful playbook, grows several and serves whichever curated, whole or no playbook scores best on fresh practice episodes. Across two memory systems, three models and three benchmarks, RBC raises average success to 66.9, against 55.5 with the whole playbook, 54.1 with no playbook and 53.8 when the agent's own judgment picks the lessons to keep.
