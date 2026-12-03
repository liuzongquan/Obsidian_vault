---
title: "WorldEdge: Persistent Task-Driven World Expansion"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38361"
tags: ["WorldEdge", "3D世界生成", "任务驱动扩展"]
---

# WorldEdge: Persistent Task-Driven World Expansion

提出WorldEdge任务驱动世界扩展框架，下一任务生成良率98.9%，布局物体碰撞率0.53%。

[阅读原文](https://arxiv.org/abs/2611.38361)

## 内容

arXiv:2611.38361v1 Announce Type: cross
Abstract: Recent advances in 3D generation have enabled diverse and interactive environments, yet most approaches focus on constructing isolated scenes rather than persistent worlds that evolve across tasks. Supporting such worlds requires accommodating new task demands while preserving existing structures and the consequences of past interactions. We introduce WorldEdge, a framework for persistent task-driven world expansion that couples task generation, world construction, and optional execution feedback. Given the current world and its interaction history, WorldEdge generates feasible tasks that guide the addition of connected rooms with task-relevant objects, validated layouts, and articulated structures. Each expansion preserves existing geometry, object identities, and interaction states, while execution feedback can inform subsequent tasks. We construct a task dataset containing 480 scenes and 3,581 tasks. Experiments demonstrate improved task-conditioned environment generation, history-dependent task generation, and layout validity over existing methods. WorldEdge achieves a 98.9% yield in symbolic next-task generation, with only 0.53% object collisions in generated layouts. WorldEdge further provides persistent interactive environments for evaluating robotic policies and video world models, advancing the construction of 3D worlds that grow with successive tasks and interactions. Our code and data will be available soon.
