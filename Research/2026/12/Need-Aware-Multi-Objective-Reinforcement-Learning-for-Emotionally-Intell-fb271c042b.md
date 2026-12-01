---
title: "Need-Aware Multi-Objective Reinforcement Learning for Emotionally Intelligent LLM Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40462"
tags: ["NeMo", "情绪支持", "多目标RL"]
---

# Need-Aware Multi-Objective Reinforcement Learning for Emotionally Intelligent LLM Agents

提出MindFlow用户模拟器与NeMo需求感知多目标强化学习框架，提升情感支持对话质量。

[阅读原文](https://arxiv.org/abs/2611.40462)

## 内容

arXiv:2611.40462v1 Announce Type: new
Abstract: In emotional support conversations, user needs are dynamic, shifting across turns between emotional soothing, cognitive guidance, and their combinations. Existing methods often optimize a single user-state objective, such as emotional relief or cognitive growth, making it difficult to capture such need shifts. In this paper, we formulate emotional support dialogue as a need-aware multi-objective optimization problem, where agents learn to generate responses that balance multiple support objectives according to users' evolving needs. We propose MindFlow, a psychologically grounded user simulator that tracks users' emotional and cognitive needs at each turn, derives state-dependent preference vectors from personalized arousal curves, and models mental-state transitions with a dual-process system. Building on MindFlow, we introduce NeMo, a need-aware multi-objective reinforcement learning framework that estimates local multi-turn effects through forward simulation and dynamically aggregates emotional and cognitive rewards based on current support preferences. By converting delayed, multi-dimensional feedback into step-level optimization signals, NeMo improves credit assignment and aligns policy learning with long-term user-state improvement. Experiments show that NeMo consistently improves user-side state metrics and response-level supportive quality, with robust generalization under both Sim2Sim and Sim2Real evaluations.
