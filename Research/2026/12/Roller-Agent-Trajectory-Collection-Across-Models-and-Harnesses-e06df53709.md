---
title: "Roller: Agent Trajectory Collection Across Models and Harnesses"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40591"
tags: ["Roller", "Agent轨迹收集", "Claude Code"]
---

# Roller: Agent Trajectory Collection Across Models and Harnesses

发布Roller，跨8种运行时收集并规范化Agent轨迹，审计推理冲突并重建训练窗口。

[阅读原文](https://arxiv.org/abs/2611.40591)

## 内容

arXiv:2611.40591v1 Announce Type: new
Abstract: Agentic development tools such as Claude Code, Codex and Google Antigravity use runtimes that manage tools and context. A runtime's session log can therefore differ from the requests sent to the model. This difference matters when trajectories are reused for training and evaluation. We present Roller, an open-source system for collecting trajectories across eight supported runtimes. Roller binds each rollout to its inputs, configuration and execution environment. It links native sessions to normalized steps and optional model-call evidence. For compacted rollouts with sufficient capture, it reconstructs training windows and marks which assistant messages contribute to the loss. In a reasoning audit spanning 196 configurations, Roller identified eight explicit conflicts and excluded all eight from the training aggregate. On held-out slide generation, blanking teacher reasoning above 2,000 characters before fine-tuning raised the grader score from 9.40 to 9.62 with 20 of 20 tasks reported complete. Blanking all reasoning yielded 9.70 with seven reported completions. These experiments illustrate why task scores, execution status and training eligibility require separate measurements.
