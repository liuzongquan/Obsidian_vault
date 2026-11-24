---
title: "RMR-VLA: Recurrent Memory Reasoning for Vision-Language-Action Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30145"
tags: ["RMR-VLA", "循环记忆", "RoboMME"]
---

# RMR-VLA: Recurrent Memory Reasoning for Vision-Language-Action Models

RMR-VLA在VLA内显式循环推理记忆与子目标，RoboMME总体66.46%、LIBERO-Mem达90.08%。

[阅读原文](https://arxiv.org/abs/2611.30145)

## 内容

arXiv:2611.30145v1 Announce Type: new
Abstract: Long-horizon, history-dependent robotic manipulation often requires acting on visual cues that have disappeared, such as an object indicated earlier or a target hidden under a moving cup. The key challenge is to maintain what past evidence means for the next action as the scene changes. We introduce Recurrent Memory Reasoning (RMR), an explicit reasoning step that connects memory to action inside a vision-language-action model (VLA), with no external reasoning model. At each update, the VLA first infers an event from visual evidence, then revises the task state and grounds a subgoal in the current scene to guide action generation. Carrying the state and subgoal across updates lets remembered identities and task progress determine the current target, doubling RoboMME success over an otherwise identical model without recurrence. Joint training lets one VLA both reason and act; because its memory decisions are text tokens with exact likelihoods, GRPO refines them from rollout rewards without making action generation stochastic. Among the compared methods, RMR-VLA achieves the best results on RoboMME (66.46% overall, 79.83% on the Reference category) and LIBERO-Mem (90.08%).
