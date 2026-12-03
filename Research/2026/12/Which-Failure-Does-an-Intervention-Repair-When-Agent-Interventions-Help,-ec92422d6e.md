---
title: "Which Failure Does an Intervention Repair? When Agent Interventions Help, and Where Self-Evolving Skills Stall"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29290"
tags: ["Agent干预", "技能", "harness"]
---

# Which Failure Does an Intervention Repair? When Agent Interventions Help, and Where Self-Evolving Skills Stall

基于约72万条轨迹的因子实验表明Agent干预相互影响而非叠加，应按其修复的失败类型选配。

[阅读原文](https://arxiv.org/abs/2611.29290)

## 内容

arXiv:2611.29290v2 Announce Type: replace-cross
Abstract: An intervention that improves one agent can break another, and adding a stronger harness on top need not repair the damage. Agent interventions such as skills, harnesses, and extra inference budget are nonetheless usually credited with one average gain, measured under one setup. We ask instead when each intervention helps and which failure it repairs. A matched factorial study over nine benchmarks, four models, four skill conditions, four harness levels, and three budgets, with about 0.72 million trajectories, changes one axis at a time. No configuration is best everywhere, interventions interact rather than add, and a harness can absorb a skill's gain, rescue a failure the skill causes, or leave the gain intact. The failure left by the current system points to the fix: missing knowledge to a stronger model, execution errors to a richer harness. Yet feedback is not recovery: a matched recovery repairs mainly failures that leave a visible error signal. Skills that evolve from the agent's own experience hit a bottleneck: they rarely beat a short human-written skill, can learn dataset shortcuts, break when moved to another model, and cannot supply missing facts, which outside information does. A benchmark-level switch to the model favored by a 20-task labeled pilot achieves both higher performance and lower cost than always using the stronger model. Agent interventions should be judged by which failure they repair and under which configuration.
