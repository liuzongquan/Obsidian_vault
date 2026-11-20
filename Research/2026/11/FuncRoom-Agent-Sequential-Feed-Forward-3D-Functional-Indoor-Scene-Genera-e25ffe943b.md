---
title: "FuncRoom-Agent: Sequential Feed-Forward 3D Functional Indoor Scene Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.29519"
tags: ["FuncRoom-Agent", "3D场景生成", "功能房间"]
---

# FuncRoom-Agent: Sequential Feed-Forward 3D Functional Indoor Scene Generation

提出面向功能目标的分段前馈3D室内场景生成框架，用递归DSL与ScenePRM奖励训练，避免测试时迭代修复。

[阅读原文](https://arxiv.org/abs/2608.29519)

## 内容

arXiv:2608.29519v3 Announce Type: replace
Abstract: We introduce Function-Room Generation, a new indoor 3D scene generation setting that creates rooms supporting explicit functional goals rather than merely visually plausible layouts. Existing agentic and executable methods improve controllability, but often depend on costly test-time generate--evaluate--revise loops, making functional room generation slow and computationally expensive. We address this challenge with three technical contributions. First, we design a recursive domain-specific language to effectively organize the hierarchical object compositions required by functional rooms, from room structure and major furniture to dense support-surface and nested small objects. It represents rooms as staged executable programs with explicit geometric and functional relations. Second, we propose a sequential feed-forward scene construction framework that distills recursive construction traces into a scene construction expert. At inference time, the expert writes executable DSL code stage by stage, and a deterministic executor directly instantiates each stage without teacher agents, online critics, or iterative repair. Third, we introduce ScenePRM, an execution-grounded process reward framework that improves the expert through reinforcement learning with functional, geometric, relational, and future-constructability feedback. We further establish a function-oriented benchmark and show state-of-the-art performance on both general indoor scene generation and function-room generation, achieving stronger functional completeness, relation correctness, geometric executability, and generation efficiency.
