---
title: "Travel Back To Move Forward: Retrospective Exploration and Evolving for Long Horizon Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.13058"
tags: ["ReTRAIL", "回退探索", "长程智能体"]
---

# Travel Back To Move Forward: Retrospective Exploration and Evolving for Long Horizon Agents

提出ReTRAIL框架，允许智能体将环境回退到早期状态并保留探索中学到的知识，用状态锚定GRPO与分支进展奖励训练，在MineSweeper、Sokoban等四个基准上优于仅加回退原语。

[阅读原文](https://arxiv.org/abs/2610.13058)

## 内容

arXiv:2610.13058v1 Announce Type: new
Abstract: Large language model agents increasingly operate in long-horizon environments where early mistakes can trigger cascading failures and trap agents in dead-end trajectories. Agents must therefore be able to proactively recover from such states and turn their exploratory experience into guidance for subsequent decisions. We introduce ReTRAIL, a framework that enables agents to rewind the environment to earlier states while preserving valid progress and carrying forward knowledge learned from abandoned exploration. The environment state moves backward while the agent's knowledge continues to move forward. ReTRAIL trains a shared policy with two complementary signals: State-Anchored GRPO compares alternative continuations from revisited states to improve execution, while a branch-advancement reward guides reflection through the progress of subsequent exploration. Experiments across four interactive benchmark MineSweeper, Sokoban, ALFWorld and ScienceWorld show that simply adding a rewind primitive provides limited benefit and can even degrade performance. In contrast, ReTRAIL enables agents to rewind from unproductive states and use insights from abandoned branches to guide subsequent exploration. These results demonstrate the value of coupling environment rewinding with experience reuse within an ongoing task for long-horizon task solving. The code is available at https://github.com/whi497/ReTRAIL.
