---
title: "EvoSteer: Online Self-Evolving Graph Orchestration via Reference-Anchored Credit Assignment"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.38661"
tags: ["EvoSteer", "图编排", "AnchorTB"]
---

# EvoSteer: Online Self-Evolving Graph Orchestration via Reference-Anchored Credit Assignment

EvoSteer实现在线自演化图编排，用锚定轨迹平衡分配信用并校验技能准入，12个数据集超越基线。

[阅读原文](https://arxiv.org/abs/2609.38661)

## 内容

arXiv:2609.38661v2 Announce Type: replace
Abstract: In recent years, LLM-based multi-agent systems have been widely applied to orchestrate tool-using agents into executable communication graphs. However, existing self-evolving orchestration still faces key challenges, including post-hoc evolution that revises the team only after the trajectory ends, credit diffusion that gives every action the same terminal advantage under confounded baselines, and skill admission that is uncalibrated and never retired. To address these challenges, we propose EvoSteer, a new paradigm of Online Self-Evolving Graph Orchestration -- the orchestrator builds a running team and repairs its plausible but failing steps from execution features and a learned value estimate. To support this paradigm, we introduce Anchored Trajectory Balance (AnchorTB), a regression-style flow-matching loss that assigns each orchestration action a coefficient by balancing subtrajectories against a frozen reference. Built on the learned flow, we further propose Validated Skill Admission, in which a candidate skill is tried before promotion and promoted only if paired evidence passes a sequential test under a shared nominal testing budget. Moreover, AnchorTB combines measured task-level reference reward statistics with prefix-dependent corrections. Experimental results on twelve datasets show that EvoSteer significantly outperforms baselines across question answering, mathematical reasoning, code generation, and interactive decision making. Our code is available at https://github.com/beita6969/evosteer.
