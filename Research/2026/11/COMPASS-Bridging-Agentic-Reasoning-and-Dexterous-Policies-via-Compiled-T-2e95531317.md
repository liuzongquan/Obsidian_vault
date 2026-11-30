---
title: "COMPASS: Bridging Agentic Reasoning and Dexterous Policies via Compiled Task Fields"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37941"
tags: ["COMPASS", "任务场", "双臂操作"]
---

# COMPASS: Bridging Agentic Reasoning and Dexterous Policies via Compiled Task Fields

COMPASS将智能体推理编译为动作空间势场筛选冻结策略动作块，双臂任务成功率从6.7%升至76.7%。

[阅读原文](https://arxiv.org/abs/2611.37941)

## 内容

arXiv:2611.37941v1 Announce Type: cross
Abstract: Everyday manipulation requires both reasoning and dexterity. A robot must interpret vague instructions, distinguish targets from similar distractors, keep track of progress, and plan spatial arrangements, while also performing precise, coordinated actions. Vision-language model (VLM) agents handle the reasoning well, but they are too slow and coarse for real-time control, whereas visuomotor policies show the opposite strengths. We present COMPASS (COMpiled Potentials for Action Selection and Steering), which bridges agentic reasoning and dexterous control through compiled task fields. Before execution, the agent reasons about the instruction and the scene, compiling its decisions into a stateful potential field over the policy's action space. At run time, the field evaluates each action chunk proposed by a frozen visuomotor policy. It keeps chunks that make progress, corrects those that deviate from the agent's decisions, and leaves the policy in full control near each target. With no agent queries in the control loop, execution remains smooth while preserving the policy's reactivity and robustness during contact-rich manipulation. On four real-world bimanual tasks, COMPASS improves the average success rate from 6.7% to 76.7%. Further experiments highlight the complementary roles of agent reasoning and policy motor skills. Project page: https://compass-field.github.io
