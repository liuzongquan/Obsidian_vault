---
title: "System-One RSI: Building Muscle Memory for Real-Time Agents through Reasoning-Guided Few-Shot Practice"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26007"
tags: ["System-One RSI", "OODA", "实时Agent"]
---

# System-One RSI: Building Muscle Memory for Real-Time Agents through Reasoning-Guided Few-Shot Practice

提出System-One RSI，用推理模型指导决策模型少样本练习，多款游戏胜率显著提升。

[阅读原文](https://arxiv.org/abs/2611.26007)

## 内容

arXiv:2611.26007v2 Announce Type: replace
Abstract: Reasoning models excel at following complex instructions and understanding task logic, but incur high latency during deliberation, whereas decision models respond quickly yet can struggle with instruction following and complex task logic. We present System-One Recursive Self-Improvement (System-One RSI), which couples an online Observe, Orient, Decide, Act (OODA) loop with an offline improvement loop. During live execution, the real-time agent follows the OODA cycle: a decision model determines task-relevant visual features, which are used by a rule-based controller to select actions. To achieve policy optimization in an outer RSI loop, the reasoning agents analyze interaction trajectories, build datasets, and fine-tune the decision model parameters or simply adjust rules and prompts. Through recursive few-shot practice, the experience gained from the reasoning agents as well as environment interaction is consolidated into the real-time agent as decision model parameters. This framework resembles the acquisition of muscle memory and enables learning from a small number of sequential real-world episodes without expert action demonstrations, sandboxing, or parallel execution, overcoming the limitations of many online RL (reinforcement learning, requiring environment sandboxing) and VLA (vision language action, requiring expert data) methods. Experiments use a 27B decision model in the game Snake, Zenless Zone Zero (ZZZ), and Black Myth: Wukong (BMW). The main experiments are performed with the controller fixed. In the game Snake, the mean score rises from 1.30 to 7.35; in an evaluated ZZZ scenario, the attack-warning accuracy increases from 44.52% to 77.98%, and the completion time among winning episodes decreases by 8.4%; in a BMW combat level, the evasive policy extends the average survival time from 108.1 to 260.5 seconds; and the offensive policy raises the win rate from 0% to 66.7%.
