---
title: "Apprentice: Teaching Visual Game Agents to Play with Programmatic Experts as Demonstrators and Step-Level Judges"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37849"
tags: ["Apprentice", "游戏智能体", "程序专家"]
---

# Apprentice: Teaching Visual Game Agents to Play with Programmatic Experts as Demonstrators and Step-Level Judges

Apprentice用程序化专家作示范与步级评判，训练统一视觉游戏智能体，45项任务成功率超基线39.7%。

[阅读原文](https://arxiv.org/abs/2611.37849)

## 内容

arXiv:2611.37849v2 Announce Type: replace
Abstract: Training visual game agents that map multimodal observations directly to native keyboard-and-mouse actions is challenging: offline imitation suffers from costly data collection, diluted action supervision, and poor generalization to unseen states, whereas online reinforcement learning struggles with sparse terminal rewards over long horizons. We propose Apprentice, a three-stage framework that trains a unified visual game agent across diverse games, leveraging lightweight programmatic experts that read internal game states during training as both offline demonstrators and online step-level judges. First, programmatic experts synthesize verified gameplay trajectories at high success rates, which are annotated offline with step-level rationales and goals. Second, Action-Focused Supervised Fine-Tuning cold-starts the agent while counteracting supervision dilution from verbose rationales and repetitive waiting steps without extra inference latency. Third, Expert-Guided On-Policy Learning updates the agent over truncated rollouts via criticality-adaptive on-policy imitation and expert-rewarded policy optimization, providing dense step-level supervision to generalize to unseen states. Across 45 tasks from nine games, our trained agent outperforms the strongest VLM baseline by 39.7% in success rate, 38.6% in progress rate, and 40.0% in task coverage.
