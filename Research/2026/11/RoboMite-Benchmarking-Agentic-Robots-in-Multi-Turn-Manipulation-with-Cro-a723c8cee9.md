---
title: "RoboMite: Benchmarking Agentic Robots in Multi-Turn Manipulation with Cross-Task Dependencies"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37041"
tags: ["RoboMite", "多轮操作", "跨任务依赖"]
---

# RoboMite: Benchmarking Agentic Robots in Multi-Turn Manipulation with Cross-Task Dependencies

提出多轮相互依赖的操作基准RoboMite，含17个任务套件与1700条演示，结构化历史表示提升4.9个点。

[阅读原文](https://arxiv.org/abs/2611.37041)

## 内容

arXiv:2611.37041v1 Announce Type: cross
Abstract: Recent advances in agentic robots have demonstrated strong manipulation capabilities by integrating foundation models with low-level control policies. However, existing manipulation benchmarks predominantly evaluate agents through isolated task episodes, leaving their ability to leverage accumulated experience across successive tasks insufficiently explored. To bridge this gap, we introduce RoboMite, a benchmark for multi-round interdependent manipulation task evaluation, where later tasks depend on information acquired or generated during earlier tasks. Specifically, RoboMite encompasses four types of cross-task dependencies: Interaction-History for tracking changes caused by prior actions, Incidental-Information for recalling details incidentally observed during earlier tasks, Evidence-Based Reasoning for determining subsequent actions by integrating evidence, and Pattern-Induction for inferring and applying user preferences. We construct 17 multi-turn task suites and develop an LLM-driven data generation pipeline, yielding 1,700 high-quality demonstrations comprising 16,622 annotated atomic task segments. We further establish a unified evaluation framework spanning agent harnesses, foundation models, and manipulation tools. Experiments demonstrate that structured representations of prior interactions improve full-sequence success by 4.9 percentage points compared with a keyframe-only baseline. Furthermore, while VLA-based manipulation slightly outperforms Code-as-Policy execution, providing privileged object pose information substantially improves the latter's full-sequence success by 21.1 percentage points, highlighting the importance of accurate object grounding.
