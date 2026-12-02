---
title: "CoIntent: A Mixture of Intent-Skill Experts for Vision-Language Robotic Manipulation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00805"
tags: ["CoIntent", "意图技能", "机器人操作"]
---

# CoIntent: A Mixture of Intent-Skill Experts for Vision-Language Robotic Manipulation

提出CoIntent，用意图技能库与路由器按状态混合多控制目标。

[阅读原文](https://arxiv.org/abs/2612.00805)

## 内容

arXiv:2612.00805v1 Announce Type: cross
Abstract: Many real-world manipulation tasks require a robot to satisfy several control objectives at once, and their relative importance changes as the task progresses. Hierarchical policies that execute one stage-wise skill at a time fix this balance inside each skill, so every new combination of objectives requires new demonstrations. We present CoIntent, which defines Intent Skills that each address a single control objective and uses a Skill Router to mix them with state-dependent continuous weights. Intent Skills are trained with reinforcement learning, reused across tasks, and added to the library only when an objective cannot be expressed by the existing skills. From the language instruction and the current observation, the Skill Router infers the task and its progress and sets the mixing ratio over all skills at every step. On four manipulation tasks, CoIntent performs all tasks with a single policy (one per tray transport speed) and achieves higher success rates than imitation-learning and VLA-based policies trained on the same data. It also better retains its performance when the position and shape of the target change, which we attribute to each skill regenerating its fine-grained motion from the current state. Finally, because the Skill Router assigns weight only to the skills it needs, the library can be extended with new skills while the existing skills remain unchanged.
