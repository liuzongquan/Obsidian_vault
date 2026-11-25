---
title: "MESSI: Multi-Expert Soccer Skill Integration for Physics-Based Character Control"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33011"
tags: ["MESSI", "足球技能", "物理角色控制"]
---

# MESSI: Multi-Expert Soccer Skill Integration for Physics-Based Character Control

提出MESSI多专家足球技能集成框架，通过共享适配器改善技能切换与连续动作。

[阅读原文](https://arxiv.org/abs/2611.33011)

## 内容

arXiv:2611.33011v1 Announce Type: new
Abstract: Physics-based soccer characters must perform diverse motor skills and transition smoothly between them, such as dribbling into a shot. However, skills that perform well in isolation may fail when executed sequentially, as preceding behaviors can leave the character and ball in unfamiliar states. We present MESSI (Multi-Expert Soccer Skill Integration), a framework that enables multiple soccer skill transitions through shared adaptation while preserving the original skill policy outside transitions. MESSI first trains eight task-competent experts using motion priors and task rewards, then distills them into a unified, skill-conditioned Transformer. Rather than retraining individual experts for different transitions, we train a shared, context-conditioned low-rank adapter on the frozen student through online reinforcement learning. Activated upon skill switching, the adapter helps the target skill handle unfamiliar entry states, while a learned exit mechanism determines when to return control to the original student. By disabling the adapter during native skill execution, MESSI preserves the original student policy by construction. Experiments across individual skills, skill transitions, and continuous skill chains demonstrate substantial improvements over direct switching, including an increase in dribbling-to-shooting success from 19.8% to 61.8%.
