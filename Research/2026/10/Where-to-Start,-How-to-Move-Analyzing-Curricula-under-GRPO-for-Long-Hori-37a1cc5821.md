---
title: "Where to Start, How to Move: Analyzing Curricula under GRPO for Long-Horizon LLM Agents"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19349"
tags: ["GRPO", "课程学习", "长程Agent"]
---

# Where to Start, How to Move: Analyzing Curricula under GRPO for Long-Horizon LLM Agents

研究GRPO下长程LLM智能体的课程设计，发现固定阈值下从接近完成处开始更有效，结果告知的工具调用选择优于GRPO。

[阅读原文](https://arxiv.org/abs/2610.19349)

## 内容

arXiv:2610.19349v1 Announce Type: cross
Abstract: Group Relative Policy Optimization (GRPO) provides no reward-relative learning signal when all rollouts receive identical rewards. In long-horizon tasks that require multiple interactions, rewards are given only upon successful task completion, making all-fail groups common early in training and limiting opportunities to practice later steps. Guide Assisted GRPO replays a successful reference prefix before the learner continues. We study how initial positions, handoff units, and movement rules affect unassisted task completion. Across three model sizes on BFCL, starting near completion is more effective under a fixed turn-level threshold rule. Finer handoffs alone do not consistently help, but outcome-informed tool-call selection outperforms GRPO on trained and untrained task categories. Guided starts also improve AppWorld success on both evaluation splits. These findings highlight where learning starts and how starting positions move as key curriculum choices.
