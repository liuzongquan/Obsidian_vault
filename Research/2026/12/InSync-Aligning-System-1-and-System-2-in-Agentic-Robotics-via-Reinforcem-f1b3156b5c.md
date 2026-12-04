---
title: "InSync: Aligning System 1 and System 2 in Agentic Robotics via Reinforcement Learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04415"
tags: ["InSync", "System2规划", "机器人RL"]
---

# InSync: Aligning System 1 and System 2 in Agentic Robotics via Reinforcement Learning

提出InSync首个通过回合级反馈对齐System2规划与System1执行的机器人强化学习框架，训练效率较GRPO最高提升4.5倍，EB-Habitat任务成功率至少高1.3倍。

[阅读原文](https://arxiv.org/abs/2612.04415)

## 内容

arXiv:2612.04415v1 Announce Type: cross
Abstract: Combining System 2 VLM planners with System 1 low-level policies is a powerful approach to agentic robotics. However, existing VLM planners often fail to track the outcomes of System 1 action execution, leading to commands that conflict with the current world state. To address this issue, we introduce InSync, the first reinforcement learning (RL) framework for agentic robotics to explicitly align System 2 planning with System 1 execution through turn-level feedback. InSync extends GRPO with a world-state verifier that provides rewards at two stages. Before execution, the verifier checks whether proposed commands account for expected state changes; after execution, it checks whether subsequent plans adapt to actual execution outcomes. The verifier is used only during training, so the planner requires no privileged world-state information at inference. Our framework supports a wide range of low-level policies, including symbolic skill executors, VLAs, and WAMs. Across EB-ALFRED and RoboLab-120, InSync consistently outperforms existing RL baselines with up to 4.5x better training efficiency than GRPO. Furthermore, InSync generalizes to unseen environments and tasks, achieving at least 1.3x higher task success and 3x fewer planning inconsistencies than prior agentic RL methods on EB-Habitat. It also transfers across low-level policies from $\pi\_{0.5}$ to Cosmos3-Nano-Policy without further training.
